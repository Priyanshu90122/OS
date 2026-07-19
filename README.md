# SmartOS-AI: Machine Learning-Enhanced CPU Scheduling Platform

SmartOS-AI is a web application that combines Machine Learning with classical Operating System scheduling techniques to predict CPU burst times and analyze scheduling performance. The platform demonstrates how predictive analytics can assist scheduling decisions while providing detailed performance metrics through an interactive web interface.

---

## Overview

Traditional CPU scheduling algorithms require accurate burst time information to achieve optimal performance. SmartOS-AI integrates trained Machine Learning models with scheduling algorithms to estimate CPU burst times from historical process data and support scheduling analysis.

The project showcases the practical application of Machine Learning in Operating Systems while providing an intuitive interface for evaluating scheduling strategies and system performance.

---

## Key Features

### Machine Learning

* CPU Burst Time Prediction using regression models
* Predictive workload analysis
* Feature engineering and data preprocessing
* Machine Learning-assisted scheduling analysis
* Model-based process performance estimation

### CPU Scheduling

* First Come First Serve (FCFS)
* Shortest Job First (SJF)
* Round Robin (RR)
* Priority Scheduling

### Page Replacement

* First In First Out (FIFO)
* Least Recently Used (LRU)
* Optimal Page Replacement

### Performance Analysis

* Average Waiting Time
* Average Turnaround Time
* System Throughput
* Scheduling comparison
* Process execution analysis

---

## Machine Learning Workflow

```text
Historical Process Data
          │
          ▼
Data Preprocessing
          │
          ▼
Feature Engineering
          │
          ▼
Regression Model
          │
          ▼
CPU Burst Time Prediction
          │
          ▼
Scheduling Analysis
          │
          ▼
Performance Evaluation
```

---

## Machine Learning Models

| Model                   | File                       | Purpose                                |
| ----------------------- | -------------------------- | -------------------------------------- |
| Predictive Model        | `predictive_model.pkl`     | CPU Burst Time Prediction              |
| Gradient Boosting Model | `predictive_model_gbr.pkl` | Regression-based Burst Time Prediction |
| Scheduler Model         | `scheduler_model.pkl`      | Scheduling Performance Analysis        |

---

## Technology Stack

| Category             | Technologies             |
| -------------------- | ------------------------ |
| Programming Language | Python                   |
| Framework            | Django                   |
| Machine Learning     | Scikit-learn             |
| Data Processing      | Pandas, NumPy            |
| Database             | SQLite3                  |
| Deployment           | Gunicorn, Heroku, Vercel |
| Version Control      | Git, GitHub              |

---

## Project Structure

```text
SmartOS-AI/
│
├── app/
├── PRD/
├── manage.py
├── db.sqlite3
├── predictive_model.pkl
├── predictive_model_gbr.pkl
├── scheduler_model.pkl
├── requirements.txt
├── runtime.txt
├── procfile
├── vercel.json
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/Priyanshu90122/SmartOS-AI.git

cd SmartOS-AI
```

### Create a Virtual Environment

**Windows**

```bash
python -m venv venv

venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv

source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Apply Database Migrations

```bash
python manage.py migrate
```

### Run the Application

```bash
python manage.py runserver
```

Open your browser and visit:

```
http://127.0.0.1:8000/
```

---

## Evaluation Metrics

The platform evaluates scheduling performance using standard Operating System metrics while supporting Machine Learning-based prediction.

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score
* Average Waiting Time
* Average Turnaround Time
* System Throughput

---

## Applications

* Intelligent CPU Scheduling
* Predictive Resource Allocation
* Cloud Workload Analysis
* Performance Optimization
* Operating System Research
* Machine Learning for Systems Engineering
* Academic Learning and Demonstration

---

## Future Enhancements

* Deep Learning-based Burst Time Prediction
* Reinforcement Learning Scheduler
* Explainable AI (SHAP)
* Multi-Core CPU Scheduling
* Real-Time Performance Monitoring
* Docker Deployment
* CI/CD Integration
* Interactive Performance Dashboard

---

## Skills Demonstrated

* Machine Learning
* Predictive Analytics
* Regression Models
* Feature Engineering
* Data Preprocessing
* Model Evaluation
* Operating Systems
* CPU Scheduling
* Page Replacement Algorithms
* Performance Optimization
* Python
* Django
* Scikit-learn
* SQLite
* Git
* GitHub

---

## License

This project is released for educational and research purposes.

---

## Author

**Priyanshu Bisht**


GitHub: https://github.com/Priyanshu90122
