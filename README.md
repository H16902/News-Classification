Project Overview
This project implements a news classification system using the Multinomial Naive Bayes algorithm. The model categorizes news articles into 5 distinct categories with high accuracy. The system processes raw news data by combining multiple text fields, applies TF-IDF vectorization with feature selection, and achieves excellent classification performance.

Dataset
The dataset consists of news articles with the following structure:

Headlines: Article titles

Description: Brief summaries

Content: Full article text

URL: Source links

Category: Target classification label (5 categories)

For training, we merged the text from Headlines, Description, and Content columns to create comprehensive input features (X), while using the Category column as our target (Y).

Key Features
Text Preprocessing: Combined multiple text fields to enhance feature richness

TF-IDF Vectorization: Converted text to numerical features with stop-word removal

Feature Selection: Used top 5000 most important features for model training

High Accuracy: Achieved 98% classification accuracy

Comprehensive Evaluation: Assessed performance using multiple metrics

Performance Metrics
The model was evaluated using:

Confusion matrix

Precision, recall, and F1-score for each category

Support values to understand category distribution

Overall accuracy metrics

Implementation Steps
Data loading and merging of text fields

Split the data into training and test datasets

Text preprocessing and cleaning

TF-IDF vectorization with stop-word removal

Feature selection (top 5000 features)

Model training with Multinomial Naive Bayes

Performance evaluation

Results analysis

Requirements
Python 3.x

pandas

scikit-learn

numpy

Usage
Clone the repository

Install required dependencies

Run the preprocessing and training scripts

Evaluate model performance

Results
The model achieved:

98% overall classification accuracy

High precision and recall across all categories

Robust performance as shown by confusion matrix analysis

Future Work
Expand to more news categories

Implement deep learning approaches

Develop a real-time classification API

Add multilingual support

Author
Geet Israni
