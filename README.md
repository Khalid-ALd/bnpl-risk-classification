# Buy Now, Pay Later risk classification

For our IS316 project, we used customer records to predict the risk level assigned to each customer in a Buy Now, Pay Later (BNPL) dataset. The three labels are Low, Medium, and High. The dataset does not document how those labels were assigned or whether customers later missed payments.

## Results

We compared a decision tree, Naive Bayes, and k-nearest neighbors. The decision tree had the highest F1 score for the High risk class on the validation set, so we selected it for the final test.

On the test set, the tree classified **1,894 of 2,000 customers correctly (94.7%)**. It identified **87.5%** of customers labeled High risk. The Medium group was harder to identify, with **59.6%** recall.

## Run the notebook

1. [Open the notebook in Google Colab](https://colab.research.google.com/github/Khalid-ALd/bnpl-risk-classification/blob/main/Group6_Notebook%20%281%29.ipynb).
2. Upload the course dataset, `6.BNPL_Financial_Default_Risk_Dataset.csv`, to the Colab session. If you keep it somewhere else, update `DATA_PATH` in the data-loading cell.
3. Run all cells from the top.

You can also [view the saved charts and results on GitHub](Group6_Notebook%20%281%29.ipynb).
