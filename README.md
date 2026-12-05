# 🎓 Predictive Analytics for E-Learning Dropouts

**An ML-based approach to identifying student dropout risk through learning engagement analytics.**

![Status](https://img.shields.io/badge/Status-Under%20Development-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Domain-Machine%20Learning-green)
![Interface](https://img.shields.io/badge/GUI-Streamlit-red)

## 📌 Project Overview

**Predictive Analytics for E-Learning Dropouts** is a machine learning-based project designed to predict student dropout risk by analyzing their engagement and learning activity patterns in online education environments.

The project uses student engagement indicators such as login frequency, course progress, assignment completion, quiz performance, video consumption, and forum interactions to classify students into three risk categories: **Low, Medium, and High**.

The primary objective is to explore how machine learning can support early identification of students who may be at risk of disengagement, helping educational institutions make more informed and proactive decisions.

🚧 **Note: This project is currently under development.** Model integration, GUI improvements, and additional functionalities are ongoing.

## 🎯 Project Objectives

- Develop a machine learning model to predict student dropout risk.
- Analyze student engagement patterns and learning activities.
- Apply data preprocessing and feature engineering techniques.
- Train and compare multiple classification algorithms.
- Evaluate model performance using appropriate classification metrics.
- Integrate the selected model into an interactive Streamlit application.
- Explore future AI-powered educational support functionalities.

## ⚙️ Complete Machine Learning Workflow

The project follows an end-to-end machine learning workflow:

1. **Data Collection:** Obtaining an online learning engagement dataset.
2. **Data Cleaning:** Handling inconsistencies and preparing the dataset for analysis.
3. **Exploratory Data Analysis (EDA):** Understanding data distributions, relationships, and engagement patterns.
4. **Feature Engineering:** Preparing relevant student engagement features for model development.
5. **Data Preprocessing:** Applying numerical scaling and categorical encoding.
6. **Train-Test Split:** Splitting the dataset into training and testing sets using an 80:20 stratified split.
7. **Model Training:** Training multiple classification algorithms.
8. **Model Evaluation:** Comparing models using accuracy, precision, recall, F1-score, and confusion matrices.
9. **Model Selection:** Selecting the best-performing classifier.
10. **Model Persistence:** Saving the trained model and preprocessing pipeline using Joblib.
11. **GUI Integration:** Integrating the prediction pipeline into a Streamlit-based interface.

## 🤖 Machine Learning Models

Five classification algorithms were trained and evaluated:

| Algorithm | Test Accuracy |
|---|---:|
| Random Forest | 82.56% |
| Extra Trees | **84.33%** |
| Gradient Boosting | 82.44% |
| XGBoost | 83.11% |
| Support Vector Machine (SVM) | 83.33% |

### 🏆 Best Performing Model: Extra Trees Classifier

The Extra Trees Classifier achieved the highest test accuracy of **84.33%** among the five evaluated models and was selected for the prediction application.

The model was further evaluated using precision, recall, F1-score, and a confusion matrix.

## 📊 Input Features

The prediction system uses the following 10 student engagement features:

| Feature | Description |
|---|---|
| Course Category | Category of the enrolled course |
| Login Frequency | Number of logins per week |
| Average Session Minutes | Average duration of a learning session |
| Course Progress | Percentage of course completed |
| Assignments Completed | Number of completed assignments |
| Quiz Average Score | Average quiz performance |
| Forum Interactions | Number of interactions in course forums |
| Video Watch Percentage | Percentage of course videos watched |
| Device Type | Device used for online learning |
| Average Minutes per Login | Average time spent per login |

### 🎯 Prediction Categories

The model classifies student dropout risk into three categories:

- 🟢 **Low Risk:** Relatively low predicted dropout risk.
- 🟡 **Medium Risk:** Moderate predicted dropout risk.
- 🔴 **High Risk:** Relatively high predicted dropout risk.

## 🛠️ Technology Stack

| Technology / Library | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Scikit-learn | Preprocessing, model training, and evaluation |
| XGBoost | Gradient boosting classification |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Joblib | Saving and loading trained model artifacts |
| Streamlit | Interactive web application |

## 🖥️ Application Interface

The project is being integrated with a Streamlit-based graphical user interface.

The planned interface allows users to enter student engagement information and obtain a predicted dropout-risk category through the trained machine learning pipeline.

*Screenshots of the application will be added as GUI development progresses.*

## 📂 Model Artifacts

The trained model and preprocessing components are saved separately to support consistent prediction:

- `extra_trees_model.pkl` – Trained Extra Trees classifier.
- `preprocessor.pkl` – Saved preprocessing pipeline.
- `model_info.json` – Model-related information and configuration.

The same preprocessing pipeline used during training must be applied to new input data before generating predictions.


## 🔮 Future Work

The project is actively being developed, with several enhancements planned to expand its capabilities.

### 1. AI-Powered Job Recommendation System
Integrate AI capabilities to recommend relevant job opportunities and career paths based on student skills, interests, learning progress, and competencies.

### 2. Student Performance Analytics
Introduce AI-driven student performance analysis to evaluate learning progress, identify areas of improvement, and provide personalized insights.

### 3. GUI Improvements
Redesign and refine the existing interface to improve readability, navigation, accessibility, and overall user experience.

### 4. Learning Management System (LMS) Integration
Explore integration with platforms such as Moodle and other Learning Management Systems to access student engagement data and support more connected learning analytics.

### 5. Student Dashboards
Develop personalized student dashboards featuring:
- Learning progress and course completion.
- Engagement statistics.
- Performance insights.
- Predicted dropout-risk category.
- Personalized recommendations.

### 6. Additional Functionalities
Explore further enhancements, including automated alerts, personalized learning recommendations, advanced analytics, and expanded reporting capabilities.

## 📈 Current Development Status

| Component | Status |
|---|---|
| Dataset Preparation | Completed |
| Data Preprocessing | Completed |
| Exploratory Data Analysis | Completed |
| Feature Engineering | Completed |
| Model Training and Comparison | Completed |
| Model Evaluation and Selection | Completed |
| Model Saving | Completed |
| Streamlit GUI Integration | In Progress |
| GUI Refinement | Planned |
| AI-Powered Recommendations | Planned |
| LMS Integration | Planned |
| Student Dashboards | Planned |


## ⚠️ Disclaimer

This project is being developed for academic and educational purposes. Model predictions are intended as experimental risk classifications and should not be treated as verified student dropout outcomes or as the sole basis for educational decisions.

## 🤝 Contributions

Suggestions, feedback, and contributions are welcome as the project continues to evolve.

## 👨‍💻 Project Status

**Currently Under Development 🚧**

The goal is to evolve this project beyond basic dropout-risk prediction into a broader AI-powered educational analytics platform.
