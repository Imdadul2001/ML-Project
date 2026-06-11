# Machine Learning Based CPU Scheduling Algorithm Selection System

## Overview

This project combines Machine Learning and Operating System concepts to automatically predict the most suitable CPU scheduling algorithm for a given process workload.

Traditional CPU scheduling algorithms such as First Come First Serve (FCFS), Shortest Job First (SJF), Priority Scheduling, and Round Robin (RR) perform differently under varying system conditions. This project trains machine learning models to identify the scheduling algorithm that is expected to provide the best performance for a given process.

The system evaluates multiple machine learning models and selects the best-performing classifier to predict the optimal scheduling algorithm.

---

## Features

- Automatic scheduling algorithm prediction
- Comparison of multiple machine learning models
- Data preprocessing and feature scaling
- Confusion matrix visualization
- Gantt chart generation for process execution
- Performance evaluation using accuracy scores

---

## Scheduling Algorithms Considered

1. First Come First Serve (FCFS)
2. Shortest Job First (SJF)
3. Priority Scheduling
4. Round Robin (RR)

---

## Machine Learning Models Used

- Support Vector Machine (SVM)
- Logistic Regression
- SGD Classifier
- Random Forest Classifier

---

## Dataset Description

The project uses a custom CPU scheduling dataset containing process-related attributes.

### Input Features

| Feature | Description |
|----------|------------|
| BT | Burst Time |
| ArrivalTime | Process Arrival Time |
| Priority | Process Priority |
| Resources | Resource Requirement |
| TimeQuantum | Time Quantum for Round Robin |

### Target Classes

| Class | Scheduling Algorithm |
|---------|----------------------|
| 0 | FCFS |
| 1 | SJF |
| 2 | Priority Scheduling |
| 3 | Round Robin |

Dataset Size: Approximately 1000 process records.

---

## Data Preprocessing

The following preprocessing steps are performed:

### Missing Value Handling

- Missing Burst Time values are replaced with mean values.
- Missing Resource values are replaced with median values.

### Feature Scaling

StandardScaler is used to normalize features before training.

---

## Project Workflow

1. Load dataset
2. Generate target labels
3. Split data into training and testing sets
4. Perform data cleaning
5. Scale features
6. Train machine learning models
7. Evaluate model performance
8. Select best-performing model
9. Generate confusion matrices
10. Predict scheduling algorithms
11. Generate Gantt chart visualization

---

## Performance Results

| Model | Accuracy |
|---------|----------|
| SVM | 92.17% |
| Logistic Regression | 84.83% |
| SGD Classifier | 87.83% |
| Random Forest | 94.00% |

### Best Model

**Random Forest Classifier**

Accuracy: **94.00%**

---

## Visualization

### Confusion Matrix

The project generates confusion matrices for all machine learning models to evaluate classification performance.

### Gantt Chart

A Gantt chart is generated using the predictions from the best-performing model to visualize process execution.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd cpu-scheduling-ml
