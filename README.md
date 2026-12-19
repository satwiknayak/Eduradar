# EduRadar – Student Early Warning System

An early-warning platform that helps teachers identify students who may need additional support before they disengage or drop out.

Built for the **Code Breaker Challenge (CBC 2.0)**.

## Project Links

- **Live Demo:** https://eduradarhacakthon01-production-9833.up.railway.app/
- **GitHub Repository:** https://github.com/satwiknayak/Eduradar
- **Developer GitHub Profile:** https://github.com/satwiknayak

---

## 1. Project Overview

### The Problem

Teachers manage large classrooms and often struggle to identify students who are falling behind. Attendance, academic performance, and behavioural information are usually stored separately, making it difficult to identify warning signs early.

### Our Solution

EduRadar brings student information together and uses a machine learning model to estimate each student's risk level. It provides teachers with meaningful insights and actionable support recommendations.

### Key Features

- **Risk Dashboard:** Class-wide overview of students categorized into low, medium, and high-risk levels.
- **Student Profiles:** Searchable student records with detailed information and risk factors.
- **ML Risk Prediction:** Machine learning pipeline trained on a 10,000-student dataset.
- **Follow-ups:** Track student interactions and suggested support actions.
- **Support Copilot:** Provides recommendations based on support guidelines stored in the `knowledge/` directory.
- **CSV Upload:** Upload student and attendance datasets for risk prediction.
- **Data Quality Checks:** Identifies missing and inconsistent data.
- **Model Evaluation:** Displays model performance metrics and test predictions.
- **Teacher Authentication:** Login-protected access to student information.
- **Responsive UI:** Modern interface with light and dark themes.

## 2. Technology Stack

| Layer            | Technologies                        |
| ---------------- | ----------------------------------- |
| Frontend         | React, Vite, Tailwind CSS           |
| Backend          | Python, FastAPI, Uvicorn            |
| Database         | SQLAlchemy                          |
| Machine Learning | Scikit-learn, Pandas, NumPy, Joblib |
| Testing          | Pytest, HTTPX                       |
| Deployment       | Docker, Railway                     |

## 3. Project Structure

```text
EduRadar/
├── backend/              # FastAPI application
├── frontend/             # React + Vite application
├── knowledge/            # Support guidelines
├── sample_data/          # Sample CSV datasets
├── processed_data/       # Cleaned and processed datasets
├── saved_model/          # Trained ML model and metrics
├── tests/                # Backend and Copilot tests
├── preprocess.py         # Data preprocessing
├── train_model.py        # Model training
├── student_support_10000.csv
├── Dockerfile
├── README.md
└── .gitignore
```

## 4. Installation and Setup

### Prerequisites

- Python 3.11 or newer
- Node.js 18 or newer
- npm
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/satwiknayak/Eduradar.git
cd Eduradar
```

### Step 2: Install Backend Dependencies

```bash
pip install -r backend/requirements.txt
```

### Step 3: Install and Build the Frontend

```bash
cd frontend
npm ci
npm run build
cd ..
```

The frontend build output is generated in `frontend/dist` and served by the backend.

### Step 4: Configure Environment Variables

The application requires teacher authentication credentials.

**Windows PowerShell:**

```powershell
$env:EDURADAR_TEACHER_USERNAME = "your_teacher_username"
$env:EDURADAR_TEACHER_PASSWORD = "your_secure_password"
```

**macOS / Linux:**

```bash
export EDURADAR_TEACHER_USERNAME="your_teacher_username"
export EDURADAR_TEACHER_PASSWORD="your_secure_password"
```

Use a strong password of at least 12 characters.

Refer to `AUTH_SETUP.md` for authentication configuration and `COPILOT_SETUP.md` for optional Copilot configuration.

### Step 5: Start the Application

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

Open:

```text
http://localhost:8000
```

Log in using the teacher credentials configured in Step 4.

### Optional: Frontend Development Mode

Run the backend in one terminal and execute the following in another:

```bash
cd frontend
npm run dev
```

### Optional: Retrain the Machine Learning Model

```bash
python preprocess.py
python train_model.py
```

This regenerates the processed datasets and saved model artifacts.

### Run Tests

```bash
pytest
```

## 5. Deployment

EduRadar supports Docker-based deployment and Railway hosting.

To deploy using Railway:

1. Connect your GitHub repository to a new Railway service.
2. Configure the required environment variables in the Railway Variables section.
3. Add `EDURADAR_TEACHER_USERNAME`.
4. Add `EDURADAR_TEACHER_PASSWORD`.
5. Configure networking and generate a public domain.
6. Verify that the application is running correctly.

**Security:** Never hardcode credentials or commit passwords, API keys, or environment files to GitHub.

## 6. How to Use

1. Open the application and log in as a teacher.
2. Review the Dashboard to understand the class-wide risk distribution.
3. Navigate to Students to view individual student profiles.
4. Examine risk factors and prediction results.
5. Use Support Copilot to get suggested support actions.
6. Record interactions and outcomes in Follow-ups.
7. Upload CSV files to evaluate new student data.
8. Use Data Quality checks to identify inconsistencies.
9. Review model performance through the Model Evaluation page.

## 7. About the Developer

**Satwik Mahesh Nayak**

- GitHub: https://github.com/satwiknayak
- Project Repository: https://github.com/satwiknayak/Eduradar
- Live Project: https://eduradarhacakthon01-production-9833.up.railway.app/

## 8. Notes

- The dataset is intended for demonstration and project evaluation.
- Do not upload real student personal information.
- Authentication credentials are configured through environment variables.
- Never commit sensitive credentials or private data to the repository.

---

**EduRadar – Helping teachers identify risks early and support students effectively.**
