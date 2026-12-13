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

```mermaid
flowchart LR
    subgraph Ingestion ["1. Data Ingestion & Prep"]
        direction TB
        A1[("🏎️ F1 Dataset 1\n(19,000 Rows)")] --> B["🔗 Append Node\nCombine Datasets\n(30,000 Rows)"]
        A2[("🏎️ F1 Dataset 2\n(11,000 Rows)")] --> B
        B --> C{"🔍 Select Node\nData_Known = 'Yes'"}
        C --> D["⚙️ Type Node\nSet Field Types & Target"]
        D --> E["📈 Statistics Node\nData Exploration"]
    end

    subgraph Engineering ["2. Feature Engineering (Derive Nodes)"]
        direction TB
        F1["Grid_Group"] --> F2["Qualifying_Group"]
        F2 --> F3["Pit_Strategy"]
        F3 --> F4["Lap_Pace_Group"]
        F4 --> F5["Speed_Category"]
        F5 --> F6["Weather_Condition"]
    end

    subgraph Modeling ["3. Modeling & Evaluation"]
        direction TB
        G["✂️ Partition Node\n70% Train | 30% Test"] --> H1["🌳 CHAID Model\nDecision Tree"]
        G --> H2["🌲 C5.0 Model\nDecision Tree"]
        G --> H3["🧠 Neural Net\nMLP Classifier"]

        H1 --> I1(["💎 CHAID Nugget"])
        H2 --> I2(["💎 C5.0 Nugget"])
        H3 --> I3(["💎 Neural Net Nugget"])

        I1 --> I2
        I2 --> I3
    end

    subgraph Output ["4. Evaluation & Export"]
        direction TB
        J["📊 Analysis Node\nAccuracy & Comparison"] --> K["🧹 Filter Node\nSelect Output Columns"]
        K --> L[("📁 Excel Export\nFinal Project Output")]
    end

    E --> F1
    F6 --> G
    I3 --> J

    style A1 fill:#0B192C,stroke:#1E88E5,color:#FFFFFF
    style A2 fill:#0B192C,stroke:#1E88E5,color:#FFFFFF
    style C fill:#1E3E62,stroke:#4FC3F7,color:#FFFFFF
    style I1 fill:#F5B041,stroke:#9C640C,color:#000000
    style I2 fill:#F5B041,stroke:#9C640C,color:#000000
    style I3 fill:#F5B041,stroke:#9C640C,color:#000000
    style J fill:#1B5E20,stroke:#66BB6A,color:#FFFFFF
    style L fill:#0B192C,stroke:#1E88E5,color:#FFFFFF

## 📁 Dataset Architecture

- **Source Files:** `F1_Data_19000_Mixed.csv` and `F1_Data_11000_Mixed.csv`
- **Dataset Type:** Synthetic Formula 1 race-performance dataset created for predictive modelling and race strategy analysis.
- **Combined Dataset:** 30,000 records
- **Verified Modelling Records:** 20,434 (`Data_Known = "Yes"`)
- **Unknown Records:** 9,566 (`Data_Known = "No"`)
- **Total Attributes:** 36 fields after feature engineering and partitioning.

### Dataset Structure

| Domain | Variables | Preprocessing & SPSS Role |
|---|---|---|
| Record Identification | `Race_ID`, `Data_Known` | `Race_ID` excluded from modelling (None). `Data_Known` used in the Select Node to retain verified records. |
| Race Information | `Season`, `Round`, `Grand_Prix`, `Circuit`, `Country` | Used as Input fields for race-related analysis. |
| Driver & Team Information | `Driver`, `Team`, `Engine` | Nominal fields assigned as Input predictors. |
| Starting Performance | `Grid_Position`, `Qualifying_Position`, `Starting_Tyre` | Used as Input predictors to analyse starting position and tyre strategy. |
| Pit Stop Strategy | `Pit_Stop_Count`, `Avg_Pit_Stop_Duration_Sec` | Input fields used to examine pit stop frequency and duration. |
| Lap Performance | `Fastest_Lap_Time_Sec`, `Avg_Lap_Time_Sec`, `Lap_Time_Consistency_Sec` | Continuous Input predictors for analysing lap speed and consistency. |
| Speed & Track Conditions | `Top_Speed_KPH`, `Track_Temp_C`, `Air_Temp_C` | Continuous Input predictors representing speed and environmental conditions. |
| Weather & Race Events | `Rain_Flag`, `Safety_Car_Laps`, `Overtakes` | Input predictors used to examine weather effects and race events. |
| Race Completion & Results | `Laps_Completed`, `Points`, `Finish_Position`, `Finish_Status` | Assigned as None to prevent outcome information from being used as model predictors. |
| Outcome Target | `Finish_Category` | Classification Target (Nominal). Four categories: `Finished_No_Points`, `Points`, `Podium`, and `Did_Not_Finish`. |
| Feature Engineering | `Grid_Group`, `Qualifying_Group`, `Pit_Strategy`, `Lap_Pace_Group`, `Speed_Category`, `Weather_Condition` | Six derived Input fields created using Derive Nodes. |
| Data Partitioning | `Partition` | Generated by the Partition Node for 70% Training and 30% Testing. |

### Target Variable Distribution

The target field `Finish_Category` contains four outcome categories across the 20,434 verified records.

| Finish Category | Count | Percentage |
|---|---:|---:|
| Finished_No_Points | 9,182 | 44.93% |
| Points | 6,246 | 30.57% |
| Podium | 2,765 | 13.53% |
| Did_Not_Finish | 2,241 | 10.97% |
| **Total** | **20,434** | **100%** |

### Feature Engineering Details

| Derived Variable | Logic / Classification |
|---|---|
| `Grid_Group` | Front Grid (1–5), Midfield (6–10), Back Grid (above 10). |
| `Qualifying_Group` | Top Qualifier (position 1–5), Other Qualifier (above 5). |
| `Pit_Strategy` | One Stop, Two Stops, Multiple Stops. |
| `Lap_Pace_Group` | Fast Pace (below 90 sec), Moderate Pace (up to 110 sec), Slow Pace (above 110 sec). |
| `Speed_Category` | Low Speed (below 300 KPH), Medium Speed (up to 320 KPH), High Speed (above 320 KPH). |
| `Weather_Condition` | Rainy or Dry, derived from `Rain_Flag`. |

### Data Preparation & Modelling

1. Two CSV datasets were combined using the Append Node.
2. The Select Node retained records where `Data_Known = "Yes"`.
3. The Type Node defined measurement levels and field roles.
4. The Statistics Node was used for descriptive data exploration.
5. Six new features were generated using Derive Nodes.
6. The Partition Node divided the verified records into 70% training and 30% testing data.
7. `Finish_Category` was used as the target for CHAID, C5.0 and Neural Network classification.
8. The Analysis Node compared model predictions against actual outcomes.
9. The Filter Node selected the required columns for final Excel export.

**Note:** This is a synthetic F1 dataset designed for academic practice and predictive modelling, not an official historical Formula 1 results database.
