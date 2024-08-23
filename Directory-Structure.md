# Directory Structure

This page provides an overview of the directory structure for the Customer Journey Analyst project. Understanding the layout of the project files and folders is essential for navigating the repository and contributing effectively.

## Root Directory

The root directory contains the main configuration files and folders necessary for the project. Below is a breakdown of each component:

```plaintext
Customer-Churn-Analysis/
├── .vscode/
├── Clustering_Analysis/
├── data/
├── Data_Preparation/
├── docs/
├── notebooks/
├── Predictive_Modeling/
├── scripts/
├── utils/
├── Video_Demonstration/
├── .env
├── .gitignore
├── config.json
├── environment.yml
├── LICENSE
├── README.md

```



### .vscode/
- **Purpose:** Contains configuration files for Visual Studio Code.
- **Files:**
  - `settings.json`: Customized settings for the project environment.

### Clustering_Analysis/
- **Purpose:** Houses files related to clustering analysis.
- **Subfolders:**
  - `optimal_clusters/`: Stores results and visualizations related to finding the optimal number of clusters.
  - `kmeans_model/`: Contains the trained K-means clustering model.
  - `visualizations/`: Includes visualizations that help interpret the clustering results.

### data/
- **Purpose:** The primary directory for all datasets.
- **Subfolders:**
  - `external/`: Data from external sources.
  - `interim/`: Intermediate datasets after initial processing.
  - `processed/`: Final datasets ready for analysis.
  - `raw/`: The original, unprocessed datasets.
  - `test/`: Test datasets used for validating models.
  - `train/`: Training datasets used to build models.

### Data_Preparation/
- **Purpose:** Focuses on data preprocessing and preparation tasks.
- **Subfolders:**
  - `preprocessed_dataset/`: Contains datasets after preprocessing.
  - `scaling_techniques/`: Includes datasets scaled using techniques like min-max scaling or standardization.
  - `testing_sets/`: Datasets used specifically for testing models.
  - `training_sets/`: Datasets used specifically for training models.
  - `visualization/`: Stores visualizations related to data preparation and preprocessing.

### docs/
- **Purpose:** Documentation related to the project.
- **Subfolders:**
  - `Data_Processing/`: Detailed documentation on data integrity, consistency, and preprocessing steps.
  - `stakeholder_documentation/`: Documentation aimed at stakeholders, summarizing key findings and insights.

### notebooks/
- **Purpose:** Contains Jupyter Notebooks used for various stages of the project.
- **Subfolders:**
  - `clustering/`: Notebooks related to clustering analysis.
  - `data_preparation/`: Notebooks focused on data preprocessing.
  - `data_preprocessing/`: Initial data cleaning and processing tasks.
  - `feature_engineering/`: Notebooks detailing the feature engineering process.
  - `predictive_modeling/`: Notebooks used for building and evaluating predictive models.
  - `reporting/`: Notebooks used for generating reports and summaries.

### Predictive_Modeling/
- **Purpose:** Contains files related to predictive modeling.
- **Subfolders:**
  - `ann_architecture/`: Files related to the architecture of artificial neural networks (ANNs).
  - `trained_model/`: Saved models after training.
  - `results/`: Predictions and model evaluation results.

### scripts/
- **Purpose:** Python scripts for various tasks within the project.
- **Files:**
  - `clustering_analysis.py`: Script for performing clustering analysis.
  - `data_preprocessing.py`: Script for preprocessing the data.
  - `data_splitter.py`: Script to split data into training and test sets.
  - `feature_engineering.py`: Script for feature engineering tasks.
  - `main.py`: Main script to run the entire project.
  - `predictive_modeling.py`: Script for predictive modeling.
  - `reporting.py`: Script to generate reports from the analysis.
  - `validate_data.py`: Script to validate the integrity and consistency of the data.

### utils/
- **Purpose:** Utility scripts used across different stages of the project.
- **Files:**
  - `data_cleaner.py`: Functions to clean and preprocess data.
  - `data_loader.py`: Functions to load data from different sources.
  - `feature_selector.py`: Functions to select and engineer features.
  - `handle_missing_and_encode.py`: Functions to handle missing values and encode categorical variables.
  - `scaler.py`: Functions to scale and normalize datasets.
  - `visualizations.py`: Functions to generate visualizations.

### Video_Demonstration/
- **Purpose:** Reserved for video demonstrations related to the project.
- **Files:**
  - This folder will house any video content created for presentations or tutorials related to the project.

### Root Files
- **.env:** Environment variables for the project.
- **.gitignore:** Specifies files and directories that should be ignored by Git.
- **config.json:** Configuration file containing project settings and parameters.
- **environment.yml:** Environment setup for Conda, specifying dependencies.
- **LICENSE:** The license governing the use of the project.
- **README.md:** The main readme file providing an overview of the project.


