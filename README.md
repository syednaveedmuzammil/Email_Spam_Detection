Email Spam Detection using LSTM

 Project Overview

This project focuses on building an Email Spam Detection system using Deep Learning (LSTM) to classify emails as Spam or Ham (Not Spam).
The goal is to automatically identify unwanted or malicious emails by learning patterns from real-world email data.
The entire workflow includes data preprocessing, visualization, model training, and evaluation, making it a complete end-to-end machine learning project.

How It Works

The dataset is cleaned by removing:
  Punctuation
  Common stopwords
  Unnecessary text like email subjects
The data is balanced to ensure equal representation of spam and non-spam emails.
Text data is converted into numerical sequences using Tokenization & Padding.
An LSTM-based neural network is trained to learn sequential patterns in email text.
The model’s performance is evaluated using accuracy and loss metrics, along with visual plots.

Features Implemented

Exploratory Data Analysis (EDA)
Data balancing for unbiased learning
Word Cloud visualization for spam & non-spam emails
LSTM-based deep learning model
Early stopping & learning rate reduction
Training vs Validation accuracy plots

Technologies & Libraries Used

Python
NumPy, Pandas – Data handling
Matplotlib, Seaborn – Data visualization
NLTK – Text preprocessing
TensorFlow / Keras – Deep Learning
Scikit-learn – Data splitting

Dataset

The project uses a CSV dataset containing email text labeled as spam or ham.
Only relevant columns are selected and processed to improve model performance.

Results

The trained model achieves high accuracy in classifying spam emails while maintaining good generalization on unseen data.
Training and validation performance is visualized for better interpretability.

How to Run the Project

Clone the repository
Install required dependencies
Place the dataset (spam_ham_dataset.csv) in the project directory
Run the Python script or notebook
