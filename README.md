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

The following diagram illustrates the complete workflow developed in IBM SPSS Modeler, from dataset preparation to predictive modelling, model evaluation and Excel export.

```mermaid
flowchart LR
    A[("📂 F1 Dataset 11000<br/>CSV File")] --> C["Append Node"]
    B[("📂 F1 Dataset 19000<br/>CSV File")] --> C

    C --> D["Select Node<br/>Data_Known = Yes"]
    D --> E["Type Node<br/>Field Roles & Measurement"]
    E --> F["Statistics Node<br/>Data Exploration"]

    E --> G["Feature Engineering<br/>Derive Nodes"]
    G --> G1["Grid Group"]
    G1 --> G2["Qualifying Group"]
    G2 --> G3["Pit Strategy"]
    G3 --> G4["Lap Pace Group"]
    G4 --> G5["Speed Category"]
    G5 --> G6["Weather Condition"]

    G6 --> H["Partition Node<br/>70% Training | 30% Testing"]

    H --> I["CHAID Model"]
    H --> J["C5.0 Model"]
    H --> K["Neural Network Model"]

    I --> L(["CHAID Nugget"])
    J --> M(["C5.0 Nugget"])
    K --> N(["Neural Network Nugget"])

    L --> O["Analysis Node"]
    M --> O
    N --> O

    O --> P["Model Accuracy<br/>& Comparison"]

    G6 --> Q["Filter Node<br/>Select Required Columns"]
    Q --> R[("📊 Excel Export<br/>Final Output")]

    classDef source fill:#0B192C,stroke:#1E88E5,color:#fff
    classDef process fill:#E8E2FF,stroke:#9C6AC0,color:#222
    classDef model fill:#DCEBFF,stroke:#4682B4,color:#222
    classDef nugget fill:#F5B041,stroke:#9C640C,color:#222
    classDef result fill:#1B5E20,stroke:#66BB6A,color:#fff

    class A,B,R source
    class C,D,E,F,G,G1,G2,G3,G4,G5,G6,H,Q process
    class I,J,K model
    class L,M,N nugget
    class O,P result
## 🧹 Data Preparation

Two simulated Formula 1 datasets were imported and combined using the Append node.

The Select node was used to retain records where `Data_Known = "Yes"` for model development.

The Type node was used to define measurement levels and field roles. The target variable was set as `Finish_Category`, while identifiers and outcome-related fields were excluded from model inputs to avoid data leakage.

## ⚙️ Feature Engineering

The Derive nodes were used to create additional categorical fields from existing race variables.

| Derived Field | Purpose |
|---|---|
| Grid_Group | Groups drivers according to grid position |
| Qualifying_Group | Identifies top qualifiers and other qualifiers |
| Pit_Strategy | Classifies pit-stop strategy |
| Lap_Pace_Group | Groups drivers by average lap pace |
| Speed_Category | Classifies top speed |
| Weather_Condition | Identifies rainy and dry conditions |

These derived fields help simplify the analysis and provide additional information for predictive modelling.

## 🤖 Classification Models

Three classification techniques were implemented in IBM SPSS Modeler.

### 1. CHAID

CHAID (Chi-squared Automatic Interaction Detection) was used to identify relationships between race-related predictors and the target variable.

The model helps identify important factors and their contribution to the classification of race outcomes.

### 2. C5.0

The C5.0 algorithm was used to develop a decision-tree-based classification model.

It helps identify decision rules and relationships between different race variables and the final outcome category.

### 3. Neural Network

The Neural Network model was used to identify complex relationships among multiple race-performance variables.

It provides another approach to predicting the target category and comparing classification performance.

## 📊 Results and Analysis

The Analysis node was used to compare the actual `Finish_Category` values with the predicted values generated by the three classification models.

### CHAID Model

- Training Accuracy: 44.93%
- Testing Accuracy: 44.17%

### C5.0 Model

- Training Accuracy: 77.85%
- Testing Accuracy: 77.54%

### Neural Network Model

- Training Accuracy: 44.91%
- Testing Accuracy: 44.99%

### Model Comparison

| Model | Training Accuracy | Testing Accuracy |
|---|---:|---:|
| CHAID | 44.93% | 44.17% |
| C5.0 | 77.85% | 77.54% |
| Neural Network | 44.91% | 44.99% |

The results show that C5.0 achieved the highest accuracy among the three models in this analysis. CHAID and Neural Network showed lower classification accuracy.

*Note: These figures are from the current Analysis output and should be updated if the final SPSS results change.*

## 📈 Predictor Importance

Predictor Importance charts were examined for the individual models to understand which variables contributed most to predicting `Finish_Category`.

The important predictors differed across the models.

- CHAID highlighted Pit_Stop_Count, Safety_Car_Laps and Grid_Group.
- C5.0 highlighted Driver, Grand_Prix and Season.
- Neural Network highlighted Lap_Time_Consistency_Sec, Fastest_Lap_Time_Sec and Top_Speed_KPH.

These findings help explain how different modelling techniques identify different patterns in race data.

## 📤 Final Output and Excel Export

A Filter node was used before the Excel node to retain only the selected fields required for the final project output.

The Excel node was then used to export the filtered dataset into an Excel file for further review and reporting.

## 💻 Software and Technologies

- IBM SPSS Modeler
- Microsoft Excel
- GitHub
- CSV Dataset

## 📁 Project Structure

```text
BGC_Rudranil-Dutta_SPSS_Project/
│
├── README.md
│
├── F1_Problem_Statement.pdf
│
├── Dataset/
│   ├── F1_Data_11000.csv
│   └── F1_Data_19000.csv
│
├── SPSS_Streams/
│   └── F1_Project_Stream.str
│
├── Screenshots/
│   ├── Data_Preparation.png
│   ├── Feature_Engineering.png
│   ├── CHAID_Model.png
│   ├── C5_Model.png
│   ├── Neural_Network.png
│   └── Analysis_Output.png
│
└── Final_Output/
    └── F1_Final_Output.xlsx
