
# SMS Spam Detection using Naive Bayes

## Overview
This machine learning project classifies SMS messages as **Spam** or **Ham (Not Spam)** using the **Multinomial Naive Bayes** algorithm.

The project uses:
- TF-IDF Vectorization
- Natural Language Processing (NLP)
- Scikit-learn

---

## Dataset
The dataset contains SMS messages with two labels:
- **ham** → Normal messages
- **spam** → Spam messages

---

## Technologies Used
- Python
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Multinomial Naive Bayes

---

## Project Workflow
1. Import required libraries
2. Load the dataset
3. Clean and preprocess data
4. Encode labels
5. Split data into train and test sets
6. Apply TF-IDF Vectorization
7. Train Naive Bayes model
8. Evaluate model performance
9. Perform Cross Validation

---

## Model Used
### Multinomial Naive Bayes
Multinomial Naive Bayes works well for text classification problems such as spam detection.

---

## Evaluation Metrics
- Classification Report
- Accuracy Score
- Cross Validation

---

## How to Run

```bash
pip install pandas scikit-learn
```

Run the notebook:

```bash
jupyter notebook
```

Open:
`github_ready_naive_bayes.ipynb`

---

## Project Structure

```text
├── github_ready_naive_bayes.ipynb
├── spam.csv
└── README.md
```

---

## Author
Rahul M Raju
