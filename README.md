# CSCI323-Project---IntelliWatt--HVAC-Energy
Explainable AI system for HVAC energy prediction, anomaly detection, and smart building energy management.

Project Overview

IntelliWatt is an AI-based decision-support project for smart building HVAC energy management. The system uses HVAC sensor readings to predict active power consumption, detect unusual operating conditions, explain important factors affecting predictions, and provide inspection recommendations for facility operators.

The project was developed in the UAE smart-building context. DAFZA electricity data is used to show seasonal electricity-demand trends, while the HVAC sensor dataset is used as the main machine-learning dataset.

IntelliWatt is designed as a decision-support prototype. It does not automatically control HVAC equipment. Instead, it helps engineers understand possible inefficient or abnormal operating conditions.

Main Features
HVAC active-power prediction using Linear Regression, Random Forest, and XGBoost
SHAP explainability to identify the most influential sensor features
Isolation Forest anomaly detection for unusual HVAC operating conditions
Terminal-based prototype for entering sensor readings and receiving outputs
Estimated operating-cost calculation
Rule-based inspection recommendations informed by HVAC engineering guidance


Running IntelliWatt on Google Colab

Google Colab is recommended because the project was developed and tested using Google Colab. No local Python installation is required.

Step 1: Open Google Colab

Go to:

https://colab.research.google.com/

Sign in using a Google account.

Step 2: Create a Copy of the Project Files

Upload Files Manually
Download the repository as a ZIP file from GitHub.
In Google Colab, click the folder icon on the left side.
Upload the ZIP file.
Extract it by running:
!unzip -q "CSCI323-Project-IntelliWatt.zip" -d /content/IntelliWatt
Move into the extracted folder:
%cd /content/IntelliWatt
Step 3: Install Required Libraries

Run this cell before running the notebooks:

!pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap

If a library is already installed, Colab will skip or update it automatically.

Step 4: Optional Google Drive Setup

Google Drive can be used to save notebooks, outputs, charts, and datasets permanently.

Run:

from google.colab import drive
drive.mount('/content/drive')

After authorising access, create a project folder:

!mkdir -p "/content/drive/MyDrive/IntelliWatt"

You can copy the project files to Drive:

!cp -r /content/CSCI323-Project-IntelliWatt "/content/drive/MyDrive/IntelliWatt/"
Step 5: Open the Notebooks

Open the notebooks in this order:

1. 323_project_cleaning_.ipynb
2. csci323_project.ipynb

The first notebook performs:

Dataset loading
Data cleaning
Missing-value handling
Feature engineering
Dataset export

The second notebook performs:

Linear Regression training
Random Forest training
XGBoost training
Model evaluation
SHAP explainability
Isolation Forest anomaly detection
IntelliWatt terminal prototype
Step 6: Check Dataset Paths

Before running the notebooks, make sure the CSV files are in the same project folder as the notebooks.

Expected files include:

hvac_cleaned.csv
building_energy_cleaned.csv
utility_comparison_of_dafza_buildings_2026-05-28_14-15-12_1.csv

If the notebook cannot find a dataset, update the path in the pd.read_csv() line.

Example:

import pandas as pd

hvac_df = pd.read_csv(
    "/content/CSCI323-Project-IntelliWatt/hvac_cleaned.csv"
)

If using Google Drive, the path may look like:

hvac_df = pd.read_csv(
    "/content/drive/MyDrive/IntelliWatt/CSCI323-Project-IntelliWatt/hvac_cleaned.csv"
)
Step 7: Run the Notebooks

In each notebook:

Click Runtime.
Select Run all.
Run the cells from top to bottom.
Do not skip earlier cells because later cells depend on cleaned data, trained models, and created variables.

If Colab disconnects or restarts, run the installation and setup cells again before continuing.

Step 8: Optional Runtime Settings

The project can run on a standard CPU runtime.

A GPU is not required for:

Linear Regression
Random Forest
XGBoost
SHAP TreeExplainer
Isolation Forest

However, a GPU runtime may be selected if available:

Runtime → Change runtime type → Hardware accelerator → GPU
Common Errors and Fixes faced by my team 
FileNotFoundError

The dataset file path is incorrect.

Check available files:

!ls /content/CSCI323-Project-IntelliWatt

Then update the pd.read_csv() path.

ModuleNotFoundError

Install the missing package:

!pip install package_name

Example:

!pip install shap xgboost
NameError: X is not defined

A previous cell was not run.

Run all earlier preprocessing and feature-engineering cells before running model-training cells.

Colab Runtime Restarted

Colab clears variables and installed packages when the runtime restarts.

Run these again:

!pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap

Then rerun the notebook from the beginning.

Expected Outputs

After running the notebooks, the project should produce:

Cleaned HVAC datasets
Model-performance results
R², MAE, and RMSE comparison tables
Predicted-versus-actual plots
Residual analysis charts
SHAP feature-importance plots
SHAP beeswarm plots
Isolation Forest anomaly-detection outputs
IntelliWatt terminal prototype results
