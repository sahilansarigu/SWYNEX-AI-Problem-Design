SMS Spam Classification Using Machine Learning

Internship: SWYNEX Technologies
Task: Task 1 – AI Problem Design

1. Project Overview

This project develops a Machine Learning model to classify SMS messages into two categories: Spam and Not Spam (Ham).

2. Problem Statement

Unwanted and fraudulent SMS messages can create problems for mobile users. This project uses Artificial Intelligence to identify spam messages automatically.

3. Target Users

- Smartphone users
- Students
- General mobile users
- People receiving unwanted messages

4. Dataset Information

Dataset: SMS Spam Collection Dataset
Source: UCI Machine Learning Repository
Total Messages: 5,572
Ham Messages: 4,825
Spam Messages: 747
Features: Label and Message

Dataset: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

5. Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Multinomial Naive Bayes

6. Methodology

1. Load the SMS dataset.
2. Examine and prepare the messages.
3. Convert text into numerical features using TF-IDF.
4. Split the dataset into training and testing sets.
5. Train the Multinomial Naive Bayes model.
6. Predict spam and non-spam messages.
7. Evaluate model performance.

7. Model Evaluation

Actual Test Accuracy: 97.04%

Confusion Matrix:

| Predicted Ham| Predicted Spam
Actual Ham| 966| 0
Actual Spam| 33| 116

The model correctly classified 966 normal messages and 116 spam messages.

8. Custom Testing Results

- Free iPhone offer – SPAM
- College message – NOT SPAM
- Cash prize offer – SPAM
- Assignment notes – NOT SPAM

9. Constraints

- The model uses a limited public dataset.
- New spam patterns may affect predictions.
- Language differences may reduce performance.
- The model may make incorrect predictions.

10. Success Criteria

The target accuracy was 90%. The trained model achieved 97.04% accuracy on the test dataset, exceeding the target.

11. Conclusion

This project demonstrates how Machine Learning can solve a real-world problem using text classification. The model successfully identifies spam and normal SMS messages.

Project Status: Completed
Internship Organization: SWYNEX Technologies
