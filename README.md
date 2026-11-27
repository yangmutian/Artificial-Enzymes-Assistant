![github](https://github.com/user-attachments/assets/058bc49e-008a-4121-95db-9fd3284cddb8)

## 🧪 Artificial Enzymes Assistant

Artificial Enzymes Assistant (AE-A) is an AI-driven framework for large-scale AE discovery, integrating data construction, model prediction, and automated screening into a unified pipeline.

This project aims to accelerate AE design by reducing reliance on manual trial-and-error and enabling efficient exploration of massive material spaces.

## 🚀 Overview

AEs have emerged as promising candidates in catalysis, biomedicine, and environmental applications. However, discovering high-performance AEs remains challenging due to the vast search space.

AE-A provides an end-to-end solution:

- 📊 Constructing large-scale AE candidate databases  
- 🤖 Training AI models to predict catalytic activity  
- 🔍 Automatically screening high-potential materials  

## 🧠 Framework
AE-A establishes an end-to-end screening pipeline for three representative AE activities:

- Peroxidase-like (POD)
- Oxidase-like (OXD)
- Catalase-like (CAT)

Each activity is implemented as an independent module and corresponds to a dedicated folder in this repository, enabling flexible experimentation and extension.

## 📁 Project Components

To illustrate the project structure, we take the **Peroxidase-like (POD)** task as an example. The directory structure for POD is organized as follows:

### 1. 🧪 Code Pipeline

The complete workflow of AE-A is implemented through a series of Jupyter notebooks:

- **Database Overview**
  - `1 databse_overview.ipynb`  
    Perform statistical analysis and visualization of the constructed database.

- **Data Preprocessing**
  - `2 process_peroxidase.ipynb`  
    Preprocess the AE dataset (e.g., cleaning, filtering, feature preparation).
  - `3 process_materials_project.ipynb`  
    Preprocess data from the Materials Project database.
  - `4 process_data.ipynb`  
    Integrate the AE database with Materials Project data to construct the final training dataset.

- **Model Training**
  - `5 model.ipynb`  
    Train the machine learning model for AE activity prediction.

- **Large-scale Screening**
  - `6 predict_materials_project.ipynb`  
    Predict potential AEs from the Materials Project database.

### 2. 📊 Database

The datasets used in this project are organized as follows:

- **Database**
  - `./data/peroxidase.xlsx`  
    Curated AE dataset collected from literature.

  - `./data/peroxidase_features.csv`  
    Feature-engineered AE dataset for model training.

- **Integrated Dataset**
  - `./data/data.csv`  
    Final integrated dataset used for model training, constructed by combining AE data with Materials Project features. 

- **Materials Project**
  - `./data/materials_project.xlsx`  
    Raw materials data obtained from the Materials Project database.

  - `./data/materials_project_features.csv`
    Feature-engineered Materials Project dataset.

  - `./data/theoretical.csv`  
    Subset of Materials Project materials that are theoretically synthesizable.

  - `./data/predict_materials_project.csv`  
    Predicted AE activity scores for all Materials Project materials. 

  - `./data/predict_pod.csv`  
    Final screened AE candidates with high predicted activity.

### 3. ⚙️ Environment

The environment dependencies are provided in the `environment.yml` file.

To reproduce the environment, run:

```bash
conda env create -f environment.yml
conda activate nanozyme
```

## 📝 Updates

- The peroxidase (POD) database has been updated and now contains 204 nanozymes.
