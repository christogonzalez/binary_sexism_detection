# Binary Sexism Detection

For the CSC380 Fall 2026 class at UA, we are tasked to complete task A from the EDOS project to address the rising issues we deal with sexism. Read the jupyter notebook for more details! This README outlines the division of labor by breaking down the following workflow into subtasks. Further planning must be done to decide what are the best options to complete the substasks given the scope in the notebook.

The plan doesn't go over implementation but outlines the planning that must be done to complete the assignment. Both teammates should work on each part of this project!

## Workflow

1. Data preprocessing
2. Feature engineering
3. Model selection and architecture
4. Training and validation
5. Evaluation and results

### 1. Data preprocessing

- [ ] Check the training data for missing text, duplicate posts, and class imbalance. Reserve the supplied 1,086-row test split for final evaluation.
- [ ] Decide how much text to clean. Raw text preserves emoji, punctuation, and unusual spelling. Light normalization can reduce vocabulary noise. Stemming or lemmatization can group word variants but may erase useful distinctions.

### 2. Feature engineering

- [ ] Choose at least **two** numerical text representations. Word tokens and bigrams capture terms and short phrases. Character n-grams capture spelling variants but are harder to interpret. Contextual subword embeddings capture surrounding meaning but require more compute. For word or character features, consider simple counts or TF-IDF, which downweights terms that appear in many posts.
- [ ] Choose what to visualize or measure. Token-length plots show how post lengths vary by class. Frequent n-grams reveal wording patterns. For a linear model, feature weights show which tokens are associated with each class.

### 3. Model selection and architecture

- [ ] Choose at least **three** classifiers. Logistic regression gives readable feature weights. A linear SVM works with sparse text and produces margin scores. Naive Bayes trains quickly and simplifies relationships among tokens. A fine-tuned transformer can model more context and takes more time to train.
- [ ] Sketch the experiment table. Check that the chosen representations and classifiers can produce at least **six feature–model combinations**.

### 4. Training and validation

- [ ] Choose a validation approach using the training split. A stratified holdout is faster. Stratified cross-validation gives a comparison across several splits and takes longer.
- [ ] Agree on how to handle class imbalance and select configurations. Consider class weights where supported, weighted F1 for overall comparison, and sexist-class recall to track how many sexist posts are missed. Fit learned features within each training fold and lock all configurations before test evaluation.

### 5. Evaluation and results

- [ ] Evaluate the locked combinations on the official test split. Report precision, recall, and F1 for both labels and the weighted average. Identify the best observed result and compare it with the assignment benchmark of **0.82 weighted F1**.
- [ ] Decide how to explain errors. A confusion matrix shows error counts, while sample false positives and false negatives help explain what the models missed. Finish the five notebook summaries, document generative AI use, and check the notebook and PDF before submission.

