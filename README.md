<div align="center">

# 🏎️ FORMULA 1 RACE PERFORMANCE PREDICTION & STRATEGY ANALYSIS

### **CHAID • C5.0 • NEURAL NETWORK — IBM SPSS MODELER**

> Analysing Formula 1 race performance and predicting race outcome categories using driver, team, qualifying, pit-stop, lap-time, speed and weather-related factors through predictive analytics and machine learning techniques.

<br/>



<br/>

[📌 Overview](#-overview) •
[🎯 Problem Statement](#-problem-statement) •
[🛠️ Project Workflow](#-project-workflow) •
[📊 Results](#-results-and-analysis) •
[📁 Project Structure](#-project-structure) •
[👨‍🎓 Author](#-author)

</div>

---

## 📊 Executive Snapshot

| Metric | Value | Description |
|---|---:|---|
| Total Dataset Records | 30,000 | Combined Formula 1 simulated dataset |
| Known Records | 20,434 | Records used for model development |
| Unknown Records | 9,566 | Records separated using Data_Known |
| Classification Models | 3 | CHAID, C5.0 and Neural Network |
| Training / Testing Split | 70% / 30% | Partition node configuration |
| Target Variable | Finish_Category | Predicted race outcome category |
| Data Preparation | IBM SPSS Modeler | Data selection, type setting and feature engineering |

---

## 📌 Overview

Formula 1 is a highly competitive motorsport where race performance depends on several factors, including qualifying position, starting grid, tyre selection, pit-stop strategy, lap-time consistency, top speed, weather conditions and safety-car periods.

This project uses IBM SPSS Modeler to analyse these factors and develop predictive classification models for understanding Formula 1 race outcomes.

The project follows a complete data-mining workflow, starting with dataset preparation and field selection, followed by feature engineering, model development, comparison and final output export.

## 🎯 Problem Statement

### Summary

Formula 1 race performance depends on several factors, including grid and qualifying positions, tyre selection, pit-stop strategy, lap-time consistency, top speed, weather conditions, and safety-car activity. Analysing these factors together can help identify important performance patterns and understand their relationship with race outcomes.

This project uses IBM SPSS Modeler to analyse a simulated Formula 1 dataset and predict race-finish categories. Data preparation, feature engineering, and classification techniques such as CHAID and C5.0 are used. The Analysis node compares actual and predicted results to evaluate model performance.

The project demonstrates how predictive analytics can support the study of F1 race performance and strategy.

📄 **Read the Full Problem Statement:**  
[View F1 Problem Statement (PDF)](F1_Problem_Statement.pdf)
## 🎯 Project Aim and Objectives

The primary aim is to develop a predictive analytics workflow in IBM SPSS Modeler for Formula 1 race performance and strategy analysis.

Objectives:

- Analyse driver, team and race-related information.
- Identify important factors affecting race outcomes.
- Create derived fields using feature engineering.
- Develop classification models using CHAID, C5.0 and Neural Network.
- Compare model performance using the Analysis node.
- Export selected project results to Excel.

## 🗺️ End-to-End Pipeline Architecture

flowchart LR
    A[("🏎️ F1 Dataset<br/>19,000 + 11,000 Records")] --> B["Append Node<br/>Combine Both Datasets"]

    B --> C["Select Node<br/>Data_Known = Yes"]

    C --> D["Type Node<br/>Set Field Types and Target"]

    D --> E["Statistics Node<br/>Data Exploration"]

    E --> F["Feature Engineering<br/>Derive Nodes"]

    F --> F1["Grid_Group"]
    F1 --> F2["Qualifying_Group"]
    F2 --> F3["Pit_Strategy"]
    F3 --> F4["Lap_Pace_Group"]
    F4 --> F5["Speed_Category"]
    F5 --> F6["Weather_Condition"]

    F6 --> G["Partition Node<br/>70% Training | 30% Testing"]

    G --> H1["CHAID Model<br/>Decision Tree"]
    G --> H2["C5.0 Model<br/>Decision Tree"]
    G --> H3["Neural Network<br/>MLP Classifier"]

    H1 --> I1(["CHAID Nugget"])
    H2 --> I2(["C5.0 Nugget"])
    H3 --> I3(["Neural Network Nugget"])

    I1 --> J["Analysis Node<br/>Model Accuracy and Comparison"]
    I2 --> J
    I3 --> J

    J --> K["Filter Node<br/>Select Required Output Columns"]

    K --> L[("📊 Excel Export<br/>Final Project Output")]

    style A fill:#0B192C,stroke:#1E88E5,color:#FFFFFF
    style B fill:#D6EAF8,stroke:#2980B9,color:#000000
    style C fill:#1E3E62,stroke:#4FC3F7,color:#FFFFFF
    style D fill:#D5F5E3,stroke:#27AE60,color:#000000
    style E fill:#FCF3CF,stroke:#D4AC0D,color:#000000
    style F fill:#E8DAEF,stroke:#8E44AD,color:#000000
    style F1 fill:#E8DAEF,stroke:#8E44AD,color:#000000
    style F2 fill:#E8DAEF,stroke:#8E44AD,color:#000000
    style F3 fill:#E8DAEF,stroke:#8E44AD,color:#000000
    style F4 fill:#E8DAEF,stroke:#8E44AD,color:#000000
    style F5 fill:#E8DAEF,stroke:#8E44AD,color:#000000
    style F6 fill:#E8DAEF,stroke:#8E44AD,color:#000000
    style G fill:#D6EAF8,stroke:#2874A6,color:#000000
    style H1 fill:#D5F5E3,stroke:#229954,color:#000000
    style H2 fill:#D5F5E3,stroke:#229954,color:#000000
    style H3 fill:#D5F5E3,stroke:#229954,color:#000000
    style I1 fill:#F5B041,stroke:#9C640C,color:#000000
    style I2 fill:#F5B041,stroke:#9C640C,color:#000000
    style I3 fill:#F5B041,stroke:#9C640C,color:#000000
    style J fill:#1B5E20,stroke:#66BB6A,color:#FFFFFF
    style K fill:#D6EAF8,stroke:#2980B9,color:#000000
    style L fill:#0B192C,stroke:#1E88E5,color:#FFFFFF
