# Spam Email Detection

A program that checks whether an email is spam or ham (not spam).

## How it works
1. Balance the data so spam and ham are equal
2. Clean the text
3. Turn words into numbers
4. Train a model (Embedding + LSTM)
5. Test it on emails it has not seen

## Tools used
Python, TensorFlow, pandas, NLTK, scikit-learn, Google Colab

## Dataset
[Spam Mails Dataset](https://www.kaggle.com/datasets/venky73/spam-mails-dataset) from Kaggle

## Result
Test accuracy: 95%

## How to run
1. Open `spam_detection.ipynb` in Google Colab
2. Download the dataset, rename it to `Emails.csv` and upload it
3. Click Runtime, then Run all

## Credits
Based on a tutorial, updated with AI help.
