Resume Classification System
A machine learning–based Resume Classification System that automatically categorizes resumes into predefined job domains using Natural Language Processing (NLP) techniques. The project demonstrates the complete ML pipeline from data preprocessing to model deployment.

->Dataset
Dataset Name: Updated Resume Dataset
Format: CSV
Features:
Resume – Resume text

->Category – Job domain label (e.g., Data Science, HR, Web Development, etc.)
Dataset contains resumes from multiple professional domains.

->Data Preprocessing
The following text-cleaning steps were applied:
Removal of URLs
Removal of hashtags and mentions
Removal of special characters and punctuations
Removal of non-ASCII characters
Extra whitespace normalization
These steps help reduce noise and improve model performance.

->Label Encoding
Resume categories were converted into numeric labels using LabelEncoder
Machine learning models require numerical input, hence categorical labels must be encoded

->Feature Extraction (Text → Numbers)
Used TF-IDF Vectorization
Stop words removed
Converted resume text into numerical feature vectors
TF-IDF helps capture the importance of words across resumes

->Machine Learning Models
Multiple models were trained and evaluated:
K-Nearest Neighbors (KNN)
Support Vector Classifier (SVC)
Random Forest Classifier (One-Vs-Rest)

->Final Model
Random Forest Classifier (One-Vs-Rest)
Chosen due to better performance and robustness for multi-class classification

->Model Evaluation
Evaluation metric: Accuracy

Model tested on unseen test data

Achieved strong classification performance across multiple resume categories
