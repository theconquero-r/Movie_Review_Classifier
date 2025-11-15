Movie Review Sentiment Classifier
Project Overview

This project implements a binary sentiment classifier for movie reviews, designed to automatically determine whether a given review expresses a positive or negative sentiment. The classifier leverages the Random Forest algorithm, which is an ensemble learning technique that combines multiple decision trees to improve prediction accuracy and control overfitting.

The dataset used is the IMDB Movie Review Dataset, which contains 50,000 reviews labeled as either positive or negative. The primary goal of this project is to build a robust machine learning model that can accurately classify reviews by understanding textual patterns, sentiment cues, and contextual hints present in user reviews.

Why Random Forest?

Robustness: Handles noisy text data effectively.

Ensemble Learning: Aggregates predictions from multiple decision trees, improving accuracy.

Feature Importance: Can indicate which words or features contribute most to sentiment classification.

Scalability: Efficient on moderately large datasets and allows parallel computation.

Text Preprocessing

Text preprocessing is a crucial step to convert raw reviews into a format suitable for machine learning. The pipeline includes:

Lowercasing – Convert all text to lowercase to maintain uniformity.

URL removal – Remove links to avoid noise from website URLs.

HTML tag removal – Strip HTML content from reviews.

Mentions removal – Remove social media handles and user mentions.

Emoji removal – Strip emojis to reduce non-textual noise.

Punctuation removal – Remove punctuation symbols to focus on meaningful words.

Extra spaces cleanup – Normalize whitespace and remove redundant spaces.

By cleaning and standardizing the text, the model can better focus on the meaningful words that contribute to the sentiment, improving overall classification performance.


# download the IMDB Dataset.csv from kaggle