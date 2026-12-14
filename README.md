# SMS Spam Detection

## Project Overview

This project is a Machine Learning application for **SMS Spam Detection**. It classifies text messages into two categories:

- **Ham:** Normal, legitimate messages.
- **Spam:** Unwanted or promotional messages.

The project uses Natural Language Processing (NLP) techniques to preprocess text messages, extract text features, and train machine learning models to identify spam messages.

## Dataset

The dataset used in this project is:

`SPAM_text _message_Data.csv`

It contains two main columns:

- `Category`: The message label (`ham` or `spam`).
- `Message`: The original SMS text.

After preprocessing, a new column called `Clean_Message` is created.

### Dataset Distribution

| Category | Number of Messages | Percentage |
|---|---:|---:|
| Ham | 4,516 | 87.6% |
| Spam | 641 | 12.4% |
| **Total** | **5,157** | **100%** |

The dataset is imbalanced, so balanced sample weights are used during model training to help address the class imbalance.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook
- Visual Studio Code

## Project Workflow

The project is organized into three notebooks:

### Notebook 1: Data Preprocessing

- Load the original SMS dataset.
- Explore the dataset and check for missing values.
- Clean and preprocess the text messages.
- Create the `Clean_Message` column.
- Save the cleaned dataset as `cleaned_sms_spam.csv`.

### Notebook 2: Feature Extraction and Model Training

- Split the data into training and testing sets (80% training, 20% testing).
- Use stratified splitting to preserve the class distribution.
- Apply balanced sample weights to address class imbalance.
- Extract text features using:
  - Bag of Words (CountVectorizer)
  - TF-IDF (TfidfVectorizer)
- Train three machine learning models:
  - Multinomial Naive Bayes
  - Logistic Regression
  - Random Forest
- Save the trained models and vectorizers in `model_artifacts.pkl`.

### Notebook 3: Model Evaluation

- Load the trained models and test data.
- Evaluate all six model configurations.
- Compare model performance using:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
- Visualize model performance.
- Generate a confusion matrix and classification report.
- Select the best-performing model.
- Test the selected model on new SMS messages.

## Model Performance

The following table shows the evaluation results on the test set:

| Vectorization | Model | Accuracy | Spam Precision | Spam Recall | Spam F1-Score |
|---|---|---:|---:|---:|---:|
| TF-IDF | Random Forest | **0.9748** | **0.9474** | 0.8438 | **0.8926** |
| Bag of Words | Logistic Regression | 0.9738 | 0.9391 | 0.8438 | 0.8889 |
| Bag of Words | Random Forest | 0.9719 | 0.9091 | 0.8594 | 0.8835 |
| TF-IDF | Logistic Regression | 0.9680 | 0.8626 | 0.8828 | 0.8726 |
| Bag of Words | Naive Bayes | 0.9496 | 0.7436 | 0.9063 | 0.8169 |
| TF-IDF | Naive Bayes | 0.9438 | 0.7083 | 0.9297 | 0.8041 |

### Best Model

The best-performing configuration is:

- **Model:** Random Forest
- **Vectorization:** TF-IDF
- **Accuracy:** 97.48%
- **Spam Precision:** 94.74%
- **Spam Recall:** 84.38%
- **Spam F1-Score:** 89.26%

The best model was selected based on its Spam F1-Score, which balances precision and recall for spam detection.

## Testing New Messages

The selected model was tested using new SMS messages.

| SMS Message | Prediction |
|---|---|
| Congratulations! You have won a free prize. Call now! | SPAM |
| Hey, are we still meeting tomorrow? | HAM |
| URGENT! You have won a cash reward. Claim it now! | SPAM |
| Can you send me the homework notes? | HAM |

The model successfully classified these example messages.

## How to Run the Project

1. Clone or download the project repository.
2. Open the project folder in Visual Studio Code.
3. Make sure Python and the required libraries are installed.
4. Open the notebooks in the following order:
   - Notebook 1: Data Understanding & Preprocessing
   - Notebook 2: Feature Extraction and Model Training
   - Notebook 3: Testing & Final Evaluation
5. Run the notebook cells sequentially.

### Install Required Libraries

Run the following command in the VS Code terminal:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk joblib jupyter
```

Make sure the dataset and generated files are available in the appropriate project directory before running the notebooks.

## Project Files

The project uses the following main files:

- `SPAM_text _message_Data.csv` — Original dataset.
- `cleaned_sms_spam.csv` — Preprocessed dataset.
- `model_artifacts.pkl` — Saved vectorizers, trained models, and test data.
- `Notebook 1` — Data preprocessing.
- `Notebook 2` — Feature extraction and model training.
- `Notebook 3` — Model evaluation and testing.

## Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be used to detect spam SMS messages.

Six model configurations were evaluated using two feature extraction techniques. The **TF-IDF with Random Forest** configuration achieved the highest Spam F1-Score of approximately **89.26%** and an accuracy of approximately **97.48%**.

The results show that machine learning models can effectively distinguish between legitimate and spam messages.