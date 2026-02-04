-
# LAB 6 — Spark ML Pipeline on Amazon EMR (Customer Churn Prediction)

**Course:** Distributed Computing  
**Estimated time:** 3 hours  
**Work mode:** Individual  
**Platform:** Amazon EMR (Apache Spark)  
**Submission:** Written report + code repository

## Lab Objectives

By completing this lab, students will be able to:
- Build an end-to-end Spark ML pipeline
- Perform distributed feature engineering using Spark
- Train and evaluate a machine learning model at scale
- Submit and monitor Spark jobs on an EMR cluster
- Understand how ML pipelines benefit from distributed execution

This lab reinforces:
- Distributed data processing
- Scalability of ML workloads
- Integration of ML with distributed systems

## Reference Material (Mandatory Reading)

Before starting, review the article:  
**Implementing Machine Learning Pipelines with Apache Spark**  
https://www.kdnuggets.com/implementing-machine-learning-pipelines-with-apache-spark

The lab follows the same logical steps but runs everything on **Amazon EMR** using a real-world churn dataset.

## Dataset: Bank Customer Churn

**Source:**  
Bank Customer Churn Dataset from Kaggle  
https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling

**Description:**  
The dataset contains ~10,000 customer records with the following features:  
- CreditScore  
- Geography  
- Gender  
- Age  
- Tenure  
- Balance  
- NumOfProducts  
- EstimatedSalary  
**Target variable:** Exited (0 = No churn, 1 = Churn)

## Project Structure
lab6-spark-churn-emr/
├── churn_pipeline.py               # Full pipeline with categorical features
├── churn_pipeline_no_cat.py        # Pipeline without categorical features (experiment)
└── README.md
text## How to Run

On the EMR master node:

```bash
# Full pipeline (with Geography & Gender)
spark-submit \
  --master yarn \
  --deploy-mode client \
  churn_pipeline.py

# Experiment: without categorical features
spark-submit \
  --master yarn \
  --deploy-mode client \
  churn_pipeline_no_cat.py
