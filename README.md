# Email-spam-classifier
Email spam classifier built with Python and scikit-learn, using CountVectorizer and Logistic Regression, with a Gradio web interface.
# Email Spam or Not Spam

A machine learning project that classifies email text as **Spam** or **Not Spam**, with a simple Gradio web app for trying it out.

## Features
- Data cleaning: removes missing values and duplicates, lowercases and trims text
- Text vectorization with `CountVectorizer` (bag of words)
- Classification with Logistic Regression
- 80/20 train-test split, evaluated using accuracy score
- Interactive web interface built with Gradio

## Tech Stack
Python, pandas, NumPy, scikit-learn, Gradio, Google Colab

## Dataset
The script expects a file named `email_spam_dataset.csv` with two columns:

| Column | Description |
|--------|-------------|
| `email` | Email text |
| `label` | `spam` or `not spam` |

## How to Run
1. Open the script in Google Colab.
2. Upload `email_spam_dataset.csv` to `/content/`.
3. Install Gradio if needed: `pip install gradio`
4. Run all cells.
5. Enter a sample email when prompted, then use the Gradio link to test more.

## Future Improvements
- Try TF-IDF and Naive Bayes
- Add precision, recall, F1-score and a confusion matrix
- Save the trained model for reuse
