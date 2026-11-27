# Emotion detection in text · Design choices

**Research question.** Given a short message, can a classifier predict its annotated emotion? A second question connects the two lecture approaches. If we give a linear SVM and a small neural network the same word features, which one recognizes the six emotions more reliably?

## 1. Define the prediction task

| Choice in the notebook | Why we made it and what it gives us |
|---|---|
| Use the DAIR-AI Emotion dataset | Each example already pairs a message with an emotion label. This makes supervised learning possible and gives us known answers for evaluation. The target is the dataset annotation. A prediction alone cannot establish what the writer actually felt. |
| Predict one of six classes per message | Each row supplies one target. Both models can therefore return one label, even when a message expresses mixed feelings. |
| Preserve the published train, validation and test files | The original 16,000 / 2,000 / 2,000 split gives us 80% for learning, 10% for development and 10% for a final estimate. Reading a CSV early is harmless. What matters is which rows supply information for fitting or model decisions. |
| Map integer labels to names and retain both | The mapping is 0 sadness, 1 joy, 2 love, 3 anger, 4 fear and 5 surprise. Names make plots and SVM errors readable. The original IDs are convenient targets for Keras. |

Dataset identified in the notebook: [DAIR-AI Emotion](https://huggingface.co/datasets/dair-ai/emotion).

## 2. Explore the training data before modeling

| Choice in the notebook | Why we made it and what it gives us |
|---|---|
| Use pandas to load the three CSVs, print their shapes and preview training rows | The shapes verify the split sizes and two input columns. The preview confirms what a message and its integer label look like before we transform them. |
| Check missing values and whitespace-only text separately | A string containing spaces can pass a missing-value check. Stripping whitespace before checking for an empty string catches that case. Training had zero missing values and zero blank texts. |
| Count repeated text independently of its label | Two identical messages may have different labels. Checking the text column alone flagged 31 occurrences beyond the first copy of each message. |
| Count labels, calculate percentages and plot bars in descending frequency | Counts show how many examples support each emotion. Percentages show the imbalance at a glance. Joy made up 5,362 rows (33.51%), while surprise had 572 (3.58%). A high overall score could mask weak performance on surprise. The 9 × 5 figure, rotated labels, titles and tight layout make the bars readable. |
| Estimate message length with whitespace splitting | Counting the words in each message gives an interpretable length summary. The median was 17, the mean 19.17 and the range 2–66. This word count describes the data. Only the text column enters the vectorizer. |
| Plot a 40-bin histogram and print descriptive statistics | The histogram shows how lengths vary and where the longer messages fall. The numerical summary gives exact reference points, including the middle half from 11 to 25 words. The bin count controls visual detail and has no effect on predictions. |

## 3. Decide what counts as one usable example

| Choice in the notebook | Why we made it and what it gives us |
|---|---|
| Inspect duplicates with `duplicated(keep=False)`, sort by text and display ten rows | Including the first occurrence puts both labels side by side. One message appears as both joy and love. Ten rows are enough for inspection. The subsequent calculation uses the whole training set. |
| Group exact text strings and count distinct labels with `nunique()` | A count above one identifies a conflict. We found **30 distinct conflicting messages**. Exact matching is transparent, although it can miss spelling variants and paraphrases. |
| Remove every training row for a conflicting message | Picking the first label would make the target depend on row order. Removing both copies of each of the 30 messages eliminated 60 rows. The trade-off is that genuinely ambiguous examples are excluded. |
| Keep one copy when labels agree and create `train_clean` | Repetition would give that message extra influence during training. Removing one further row left **15,939** examples. A separate table preserves the original for checking the calculation. |
| Remove validation texts already in clean training, then apply the same within-split consistency rule | This keeps evaluation focused on unseen messages. Group-wise `transform("nunique")` puts the label count on each original row so the filter stays aligned. One copy of each consistent text remains. The validation set contains **1,991** messages. |
| Exclude test texts used in clean training or validation, then clean test duplicates | This keeps the three sets of retained messages distinct. The test set contains **1,986** examples. Its scores describe this cleaned population, including the decision to exclude conflicting annotations. |

## 4. Give both models the same representation

| Choice in the notebook | Why we made it and what it gives us |
|---|---|
| Use scikit-learn's default `TfidfVectorizer()` on message text | Each vocabulary term gets a column. Term frequency reflects how often it appears in the message. Inverse document frequency gives more weight to terms that occur in fewer training messages. The resulting features are easy to relate to individual words. |
| Keep the default word-level settings | The vectorizer lowercases text, normally keeps tokens of at least two word characters, uses individual tokens, applies smoothed IDF and L2-normalizes each nonzero message vector to unit length. There is no custom stemming or stop-word list. These defaults keep the experiment simple. Word order and phrase-level negation are lost. |
| Learn the vocabulary and IDF only in `fit_transform(train_clean["text"])` | The training matrix has **15,939 rows × 15,172 columns**. Each validation or test message is encoded with `transform()`, preserving the feature meanings and preventing held-out vocabulary statistics from leaking into training. Unseen words get no column. |
| Keep the representation sparse and reuse the same matrices | Most messages use only a few vocabulary words. Sparse storage avoids materializing every zero. Reusing the matrices makes the classifier the main experimental difference. Neither approach uses pretrained word embeddings. |

## 5. Choose and train the classifiers

| Choice in the notebook | Why we made it and what it gives us |
|---|---|
| Start with `LinearSVC`, as in lecture 10.02 | A linear score per class works naturally with many sparse word features. The model learns weights and intercepts from the named labels. Its default multiclass strategy fits one class against the rest and predicts the class with the highest decision score. |
| Use `random_state=0` and otherwise keep the SVM defaults | The seed controls randomness when the selected solver uses it. Zero is arbitrary. Default regularization and class weights give a straightforward reference model. We did not search for an optimal setting or rebalance training classes. |
| Compare a Keras sequential network inspired by lecture 11.01 | A sequential model expresses the calculation as a short sequence of layers. The input shape comes from the actual TF-IDF matrix, and `sparse=True` accepts that representation. This makes the comparison possible without introducing a second text-processing method. |
| Use one hidden layer of 20 dense units with ReLU | Each unit learns a weighted combination of input features. ReLU keeps positive activations and sets negative ones to zero. The output can combine these learned patterns nonlinearly. Twenty units is a simple lecture-sized choice. The experiment does not establish that it is optimal. |
| Use six softmax outputs | The dataset has six mutually exclusive target IDs. Softmax turns the six scores into a distribution summing to one for each message. These model probabilities can still be poorly calibrated. |
| Use sparse categorical cross-entropy and integer labels | The loss penalizes low probability on the annotated class. “Sparse” in the loss name means one integer target per row. The sparse TF-IDF input is a separate storage choice. `to_numpy()` passes the target column as an array. |
| Train with Adam, batches of 64 and five epochs per fit | Adam adjusts the weights using gradients. A batch gives one update from up to 64 messages. An epoch is one pass over the training set. These fixed settings give a manageable comparison. The notebook uses no validation-based early stopping or hyperparameter search. |
| Set the Keras seed to zero and suppress training progress | Setting the seed before model creation helps repeat initialization. `verbose=0` keeps the saved output compact. Repeating the training cell alone continues from the current weights. Rebuild the network before reproducing a five-epoch comparison. |
| Predict on `X_val` and take `argmax(axis=1)` | Each message produces six probabilities. Taking the largest along the class axis yields its predicted integer ID. Keras predictions are compared with numeric labels and SVM predictions with their equivalent names. |

## 6. Decide how to judge success

| Choice in the notebook | Why we made it and what it gives us |
|---|---|
| Use accuracy and macro-F1 on the same validation rows | Accuracy counts every message equally. Macro-F1 averages the six class F1 scores equally, so weak recognition of rare emotions stays visible. Equal weight in evaluation does not change how either model was trained. |
| Print the SVM classification report to three decimals | Precision measures how often a prediction of a class is correct. Recall measures how often the model finds the actual class. F1 is their harmonic mean, and support is the actual class count. The report separates errors hidden by the overall accuracy. |
| Plot the SVM confusion matrix with integer counts | Rows are actual emotions and columns are predicted emotions. Using the classifier's class order on both axes aligns the labels. An 8 × 6 blue heatmap with printed counts, labeled axes and no color bar makes each count directly readable. Of 81 actual surprise messages, 63 were recognized. The 18 misses went to fear (7), joy (6) and sadness (5). |
| Compare classifiers on validation and report a separate SVM test result | The validation scores compare the two trained approaches on identical examples. The SVM test score estimates its performance on another split. The notebook computes the SVM test result before its Keras section. Only the validation rows below support a head-to-head comparison. |
| Keep saved outputs and report the scope of the conclusion | The assignment asks for an executed notebook. A reader can inspect the figures and results directly. The evidence covers one dataset split, representation and model setup. It cannot establish that linear models always outperform neural networks. |

### Results to use in the presentation

| Model and split | Messages | Accuracy | Macro-F1 |
|---|---:|---:|---:|
| Linear SVM · validation | 1,991 | 90.4% | 0.878 |
| Keras network · validation | 1,991 | 88.3% | 0.845 |
| Linear SVM · test | 1,986 | 89.4% | 0.844 |

Use the figures from your final saved run. The table reproduces the current notebook outputs. The training cell requests five epochs each time it runs, and saved output alone cannot establish the training history of an interactive kernel.
