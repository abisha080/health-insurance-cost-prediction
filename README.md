🩺 Health Insurance Cost Prediction API

This project is an end-to-end Machine Learning + FastAPI application that predicts health insurance costs based on user demographics, lifestyle, and medical history.

It includes data preprocessing, feature engineering, model comparison, API development, and testing using Hoppscotch.

🚀 Features

Exploratory Data Analysis (EDA)

Data preprocessing & feature engineering

Log-transformed target variable for better prediction

Model comparison:

Linear Regression

Random Forest Regressor

Automatic best model selection

Model persistence using joblib

REST API built using FastAPI

API tested using Hoppscotch

Version-controlled and hosted on GitHub

🛠️ Tech Stack

Python

Pandas, NumPy

Scikit-learn

FastAPI

Uvicorn

Joblib

Hoppscotch

Git & GitHub

📊 Dataset

The dataset contains insurance-related attributes such as:

Age

BMI

Number of children

Claim amount

Past consultations

Past hospitalizations

Smoking status

Gender

Region

Salary to expense ratio

The target variable is:

Insurance Charges

🤖 Model Training

Target variable (charges) is log-transformed to handle skewness

Models trained:

Linear Regression

Random Forest Regressor

Evaluation metrics:

R² Score

RMSE

Best model selected automatically based on lowest RMSE

🔌 API Endpoints
🟢 Home

GET /

Returns a welcome message.

🟢 Predict Insurance Cost

POST /predict

Sample Request Body (JSON)
{
  "children": 2,
  "Claim_Amount": 25000,
  "past_consultations": 5,
  "Number_of_past_hospitalizations": 1,
  "salary_to_expense_ratio": 1.8,
  "sex_male": 1,
  "smoker_yes": 0,
  "region_northwest": 0,
  "region_southeast": 1,
  "region_southwest": 0
}

Sample Response
{
  "predicted_insurance_cost": 6005.50
}

🧪 API Testing

The API was tested using Hoppscotch Desktop:

Method: POST

URL: http://127.0.0.1:8000/predict

Content-Type: application/json

▶️ How to Run Locally
1️⃣ Clone the repository
git clone https://github.com/your-username/insurance-cost-prediction-api.git
cd insurance-cost-prediction-api

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Run the API
uvicorn main:app --reload

4️⃣ Open in browser

Swagger UI:
http://127.0.0.1:8000/docs

Hoppscotch / Postman for testing

📁 Project Structure
insurance_project/
│
├── main.py
├── artifacts/
│   ├── insurance_model.pkl
│   └── scaler.pkl
├── .gitignore
└── README.md

🎯 Future Improvements

Deploy API using Render / Railway

Add authentication

Add input validation using Pydantic models

Improve model performance with hyperparameter tuning

Add CI/CD pipeline

👩‍💻 Author

Abisha C
Aspiring Data Scientist / ML Engineer
GitHub: https://github.com/abisha080