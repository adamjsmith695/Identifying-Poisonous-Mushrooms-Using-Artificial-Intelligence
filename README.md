NOTE: `CS3AM_MushroomIdentificationUsingAI.ipynb` was created using **Google Colab**: https://colab.research.google.com/ - recommended for usage of this file. **Ensure to upload `mushrooms.csv` into the Google Colab runtime before using**.

# Mushroom Identification with AI

## Overview
A **machine learning project** for predicting whether mushrooms are **edible or poisonous** using the **UCI Mushroom Dataset**, tackling a classic binary classification problem. The project emphasises **feature engineering and model evaluation**, showing how careful treatment of categorical data can significantly impact performance.  

## Key Features
- **Custom one-hot encoding** of all categorical traits (cap shape, colour, odour, gill properties, spore prints, etc.), rather than relying on automated methods.  
- Implemented and compared **Logistic Regression, Decision Trees, and K-Nearest Neighbours**.  
- Built a simple **neural network baseline** for comparison with traditional models.  
- Full preprocessing pipeline to clean, transform, and prepare the dataset.  
- Model performance compared using accuracy and cross-validation.  

## Tech Stack
- **Python**  
- **Jupyter Notebook**  
- **scikit-learn** – preprocessing and ML algorithms  
- **NumPy / Pandas** – data handling  
- **Matplotlib** – visualisation  

## Dataset
The project uses the **UCI Mushroom Dataset**, containing over 8,000 records.  
All features are **categorical descriptors**, including:  
- Cap shape, surface, and colour  
- Odour  
- Gill attachment, spacing, and size  
- Spore print colour  
- Habitat and population  

Each entry is labelled as **edible or poisonous**, making it a binary classification problem.  

## How It Works
1. **Data Cleaning** – verified dataset integrity and prepared categorical inputs.  
2. **Feature Engineering** – applied custom one-hot encoding to every attribute, ensuring clear and consistent representation of mushroom traits.  
3. **Model Training** – trained multiple models (Logistic Regression, KNN, Decision Trees, Neural Network).  
4. **Evaluation** – compared model accuracy using cross-validation to measure predictive strength.  

## Usage
1. Clone or download the repository.  
2. Open the Jupyter Notebook (.ipynb file) in Google Colab (https://colab.research.google.com/).
3. In the left side pane, upload `mushrooms.csv` into the runtime.
4. Once it's fully uploaded (blue icon indicates progress), run cells step by step to preprocess the data, train models, and view results.  
5. Experiment with parameters (e.g. K in KNN, tree depth) to see performance changes.  

## Results
- **Decision Trees** achieved the strongest performance, reflecting their ability to handle categorical, non-linear data.  
- **Custom one-hot encoding** gave full control over representation, avoiding hidden assumptions from automated methods.  
- All tested models achieved high accuracy, but tree-based methods proved the most interpretable and effective.  

## Learning Outcomes
- Practised an **end-to-end ML workflow** from dataset preprocessing to evaluation.  
- Learned the importance of **feature representation** in categorical datasets.  
- Compared traditional ML models against a basic **neural network baseline**.  
- Gained confidence in structuring and presenting a full AI project.  

## Future Work
- Add **hyperparameter tuning** for each model to maximise performance.  
- Explore **ensemble methods** (Random Forests, Gradient Boosting) for improved results.  
- Extend analysis with **feature importance ranking** to identify the strongest predictors of toxicity.
  
