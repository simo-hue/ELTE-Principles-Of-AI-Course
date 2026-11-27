# Emotion detection · Oral exam practice

Answer each question aloud before opening its model answer. In VS Code, open the Markdown preview to use the reveal controls. Aim to explain the idea in your own words and support it with one number or example from your notebook.

## Task and data

### 1. Can you explain your experiment in 30 seconds?

<details>
<summary>Reveal model answer</summary>

I predicted one of six emotions from a short message. I cleaned the three supplied data splits, represented each message with TF-IDF and compared a linear SVM with a small Keras network. On the same validation messages, the SVM had the higher macro-F1. Its held-out test accuracy was 89.4%.

</details>

### 2. Where did your labels come from, and what does a correct prediction mean?

<details>
<summary>Reveal model answer</summary>

The DAIR-AI Emotion dataset supplies an integer label for each message. I mapped the IDs to sadness, joy, love, anger, fear and surprise. A correct prediction matches the supplied annotation. A single annotation can simplify a message that expresses several emotions.

</details>

### 3. Why did you keep three separate splits?

<details>
<summary>Reveal model answer</summary>

The supplied splits contain 16,000 training, 2,000 validation and 2,000 test rows. Training determines the vocabulary and model weights. Validation lets me compare approaches. The held-out test set gives me a final estimate for the SVM.

</details>

### 4. What did the exploratory analysis tell you that influenced evaluation?

<details>
<summary>Reveal model answer</summary>

Joy accounts for 33.51% of the original training set and surprise only 3.58%. That motivated reporting macro-F1 alongside accuracy. Each emotion then contributes equally to one score, even though the frequent classes contribute more messages.

</details>

### 5. Why check blanks separately from missing values, and why measure length?

<details>
<summary>Reveal model answer</summary>

Whitespace can be stored as a valid string even though it carries no words. I checked both conditions and found neither in training. Whitespace word counts showed a median of 17 and a range of 2–66. I used length to describe the messages. The model receives only features derived by the vectorizer.

</details>

### 6. How can there be 31 duplicates, 30 conflicts and 61 removed rows?

<details>
<summary>Reveal model answer</summary>

They count different things. There were 31 occurrences beyond the first copy of each repeated text. Thirty distinct messages had conflicting labels, and removing every copy removed 60 rows. One extra same-label copy brought the total removed to 61, leaving 15,939 training rows.

</details>

### 7. Why discard both copies of a message labeled joy and love?

<details>
<summary>Reveal model answer</summary>

Keeping the first label would let row order decide the answer. For this single-label experiment I excluded conflicting messages and retained one copy when the labels agreed. That gives each retained text one target and one vote, although it removes some genuinely ambiguous language.

</details>

### 8. How did you keep overlap from inflating the scores?

<details>
<summary>Reveal model answer</summary>

I excluded exact training messages from validation, then excluded messages used in cleaned training or validation from test. Within each held-out split I also removed conflicts and collapsed agreeing duplicates. That left 1,991 validation and 1,986 test examples. Similar paraphrases can still survive exact matching.

</details>

## Features and the SVM

### 9. What does one row of X_train represent?

<details>
<summary>Reveal model answer</summary>

One row represents one cleaned training message. Its 15,172 columns correspond to training vocabulary terms. Only a small fraction are present in a short message, so most entries are zero.

</details>

### 10. Can you explain TF-IDF with a concrete example?

<details>
<summary>Reveal model answer</summary>

Suppose “terrified” occurs in a message but in relatively few training messages overall. Its presence can receive more weight than a word found almost everywhere. TF measures occurrence within the message, IDF reflects rarity across training messages, and the default vectorizer normalizes the resulting row.

</details>

### 11. Why call fit_transform on training and only transform on validation and test?

<details>
<summary>Reveal model answer</summary>

Fitting learns the vocabulary and IDF weights. Transforming applies those learned quantities. Refitting on validation could change the meaning of a column and let evaluation messages influence the representation. An unseen word is simply ignored at prediction time.

</details>

### 12. What information does your text representation lose?

<details>
<summary>Reveal model answer</summary>

Word order is lost. For example, “I fear surprise” and “I surprise fear” contain the same tokens, so unigram TF-IDF gives them the same vector. A different classifier taking that vector cannot recover the order either.

</details>

### 13. Are the two models using embeddings?

<details>
<summary>Reveal model answer</summary>

Both receive the same TF-IDF vocabulary features. “Scared” and “terrified” have separate columns. Either model can learn that both help predict fear from labeled examples. We did not supply a learned word-embedding representation.

</details>

### 14. Why doesn’t the SVM need neural-network layers?

<details>
<summary>Reveal model answer</summary>

A linear SVM has its own learning rule. It learns feature weights and an intercept for each one-versus-rest decision score, then predicts the emotion with the highest score. Layers become relevant in the second experiment because that classifier is a neural network.

</details>

### 15. What happens on LinearSVC(random_state=0), and what happens on fit?

<details>
<summary>Reveal model answer</summary>

The first line constructs a classifier. The seed controls randomness if the solver uses it. The value zero has no connection to the sadness label. The fit call is where the classifier actually learns from training vectors paired with known emotions.

</details>

### 16. Why give Keras exactly the same TF-IDF features?

<details>
<summary>Reveal model answer</summary>

I wanted to change one major thing: the classifier. Sharing the split, cleaned messages, vocabulary, IDF weights and validation metrics makes the results directly comparable. Switching to embeddings at the same time would make a score difference harder to interpret.

</details>

## The neural network

### 17. Walk me through the network from input to prediction.

<details>
<summary>Reveal model answer</summary>

A message enters as a sparse vector with 15,172 features. A dense hidden layer computes 20 ReLU activations. The final dense layer returns six softmax probabilities, and the index of the largest probability gives the predicted emotion ID.

</details>

### 18. Why use ReLU and why choose 20 hidden units?

<details>
<summary>Reveal model answer</summary>

ReLU takes the positive part of a weighted sum. This allows nonlinear combinations of word features. Twenty units follows the small example from lecture 11.01 and keeps the comparison straightforward. We did not tune the width, so I would not claim 20 is optimal.

</details>

### 19. Why use softmax and sparse categorical cross-entropy together?

<details>
<summary>Reveal model answer</summary>

Softmax produces six probabilities that sum to one, appropriate when each example has one target. Cross-entropy penalizes assigning low probability to the correct emotion. The sparse version accepts integer class IDs directly, so I can use the original label column.

</details>

### 20. What does sparse mean in the input and in the loss function?

<details>
<summary>Reveal model answer</summary>

For the input it means most word weights are zero, so the matrix can store just its nonzero entries. For the loss it means a target is represented by one integer, such as 4 for fear. Those are two independent design choices.

</details>

### 21. What do Adam, batch size 64 and five epochs each control?

<details>
<summary>Reveal model answer</summary>

Adam uses gradients to update the trainable weights. A batch contains up to 64 messages used for one update. Five epochs means one fit call makes five passes over the 15,939 training examples. These settings define the experiment and were not selected through a hyperparameter search.

</details>

### 22. If you press Run on the training cell again, is it the same experiment?

<details>
<summary>Reveal model answer</summary>

It continues from the existing network weights, so it adds another five epochs. To repeat the intended run, I restart the kernel and execute the notebook in order. The seed is set before the network is constructed. The scores I quote should match that saved run.

</details>

## Evaluation and interpretation

### 23. How can models with different output formats be compared fairly?

<details>
<summary>Reveal model answer</summary>

The SVM predicts names, and I compare them with the mapped validation emotion names. For Keras I use argmax across the six probabilities for each message and compare with integer IDs. Both comparisons mean the same thing because the mapping is fixed and the validation rows are identical.

</details>

### 24. Why use macro-F1 when you already have accuracy?

<details>
<summary>Reveal model answer</summary>

Accuracy is the proportion of all messages classified correctly. Macro-F1 calculates F1 for each emotion and averages the six values equally. A model can earn high accuracy on common emotions while missing many surprise examples. Macro-F1 gives that problem more influence on the overall score.

</details>

### 25. Explain precision, recall, F1 and support using surprise.

<details>
<summary>Reveal model answer</summary>

On validation the SVM correctly labeled 63 surprise messages. It predicted surprise 75 times, so precision was 63/75 or 84.0%. There were 81 actual surprise messages, so recall was 63/81 or 77.8%. Support was 81, and the harmonic mean of precision and recall gave an F1 of 0.808.

</details>

### 26. How do you read the confusion matrix, and what did it reveal?

<details>
<summary>Reveal model answer</summary>

I choose a row for the actual emotion and move across columns for predictions. The diagonal contains correct predictions. Of the 18 actual surprise messages the SVM missed, seven were predicted as fear, six as joy and five as sadness. The counts identify an error pattern. Reading the texts would help investigate its cause.

</details>

### 27. Which model would you present as the stronger choice?

<details>
<summary>Reveal model answer</summary>

On the same validation split, the SVM reached 90.4% accuracy and 0.878 macro-F1. The saved Keras run reached 88.3% and 0.845. I would present the SVM as stronger for this experiment because both metrics favor it. These results do not establish a general ranking of model families.

</details>

### 28. The SVM test macro-F1 is 0.844 and the network scored 0.845. Did the network win?

<details>
<summary>Reveal model answer</summary>

Those scores come from different splits. The direct comparison is validation against validation: 0.878 for the SVM and 0.845 for Keras. Only the SVM has a reported test result, based on 1,986 messages. We cannot infer the network’s test ranking from this notebook.

</details>

### 29. Does the gap between SVM validation and test scores prove overfitting?

<details>
<summary>Reveal model answer</summary>

Validation accuracy was 90.4% and test accuracy was 89.4%. Macro-F1 fell from 0.878 to 0.844. The samples and their difficulty can differ. That gap alone cannot diagnose overfitting. I would inspect per-class support and errors before proposing a cause.

</details>

### 30. If you had time for one follow-up experiment, what would you change?

<details>
<summary>Reveal model answer</summary>

I would try word bigrams alongside unigrams to capture short phrases such as “not happy”. I would keep the classifier and cleaned splits fixed and compare validation macro-F1. This would test a specific limitation of the current representation. It is a proposed experiment, not a result.

</details>
