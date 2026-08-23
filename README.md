# Seismic Risk Analysis & Catastrophic Earthquake Classification

A machine learning and geospatial analysis project focused on studying historical seismic activity in **Japan and India** and exploring the classification of catastrophic earthquake events using spatial and temporal earthquake characteristics.

## Project Overview

This project uses historical earthquake data from the **Global Seismic Events 2000–2025 dataset** to analyze seismic patterns and develop a machine learning pipeline for catastrophic earthquake classification.

The workflow combines:

* Seismic data preprocessing
* Geospatial analysis
* Regional earthquake visualization
* Density-based spatial clustering
* Temporal feature engineering
* Time-based train-test splitting
* XGBoost classification
* Rare-event model evaluation

## Study Regions

The analysis focuses on two seismically important regions:

* **Japan**
* **India**

Earthquake records are geographically filtered for each region and analyzed separately before being combined for predictive modelling.

## Project Workflow

### 1. Data Acquisition & Preprocessing

Historical earthquake records are loaded and cleaned by retaining valid values for essential seismic attributes such as:

* Latitude
* Longitude
* Magnitude
* Depth
* Timestamp

The earthquake timestamps are converted into datetime format and the dataset is arranged chronologically.

### 2. Geospatial Analysis

Earthquake coordinates are converted into geographic points using **GeoPandas** and **Shapely**.

Separate geographic datasets are created for Japan and India, allowing seismic events to be visualized and analyzed spatially.

### 3. Seismic Zone Clustering

**DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** is used to identify geographic concentrations of earthquake activity.

The clustering process uses the **Haversine distance metric** so that distances between latitude-longitude coordinates are handled appropriately.

### 4. Temporal Feature Engineering

Historical activity within each seismic cluster is used to generate features such as:

* Tremors during the previous 7 days
* Tremors during the previous 30 days
* Average earthquake depth during the previous 30 days
* Geographic coordinates
* Seismic cluster ID

These features provide information about recent seismic behaviour surrounding each event.

### 5. Catastrophic Event Classification

An earthquake is labelled as **catastrophic when its magnitude is greater than or equal to 7.0**.

An **XGBoost classifier** is trained using the engineered seismic features.

Because catastrophic earthquakes are extremely rare compared with normal seismic events, class weighting is incorporated during model training.

### 6. Time-Based Validation

Instead of randomly splitting historical earthquake records, the project uses a chronological train-test split.

Events occurring **before 2021** are used for training, while events from **2021 onward** are used for testing.

This provides a more realistic evaluation in which historical seismic activity is used to classify later events.

## Model Evaluation

The model is evaluated using metrics including:

* Precision
* Recall
* F1-score
* Classification accuracy
* Precision-Recall AUC / Average Precision

The experiment demonstrates an important limitation of rare-event prediction: **high overall accuracy does not necessarily indicate successful catastrophic-event detection**.

The catastrophic class contains very few examples, making class imbalance one of the major challenges of the project.

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* GeoPandas
* Shapely
* Matplotlib
* Scikit-learn
* XGBoost
* KaggleHub

## Dataset

**Global Seismic Events 2000–2025**

The project uses historical earthquake records containing seismic attributes including earthquake location, magnitude, depth, timestamp, and associated event information.

The dataset is accessed through KaggleHub within the project notebook rather than storing the complete dataset directly in this repository.

## Repository Structure

```text
Seismic-Risk-Analysis/
│
├── README.md
├── Seismic_Risk_Analysis_and_Prediction.ipynb
│
├── figures/
│   └── Project visualizations
│
└── reports/
    └── Project documentation
```

## Key Learning Outcomes

This project demonstrates the application of machine learning to geospatial and time-dependent data, including:

* Processing large real-world seismic datasets
* Working with geographic coordinate data
* Applying density-based clustering
* Engineering rolling temporal features
* Handling highly imbalanced classification problems
* Using chronological validation for time-dependent datasets
* Interpreting ML performance beyond simple accuracy

## Future Scope

The project can be extended through:

* Additional seismic and geological features
* Improved techniques for handling extreme class imbalance
* Classification-threshold optimization
* Alternative machine learning models
* Longer and more diverse earthquake datasets
* More detailed seismic-zone modelling
* Real-time seismic data integration

## Disclaimer

This project is developed for **academic and educational purposes**. The machine learning model is an experimental analysis of historical earthquake data and **should not be interpreted or used as an operational earthquake prediction or early-warning system**.
