
# Green Solvent Prediction  

This repository contains the model and data files for predicting solvent sustainability based on the GlaxoSmithKline (GSK) Solvent Sustainability Guide. Solvent sustainability is quantified using the Composite Greenness Score (G-Score), which incorporates Environment, Health, Safety, and Waste (EHSW) considerations and Life Cycle Assessment (LCA) factors.
  

## Repository Contents  

1. **GSK_data/**: This folder contains the GSK-based Composite Greenness Score (G-Score) data for 154 solvents.  
2. **ProductionModel.ipynb**: A Jupyter Notebook script for making composite greenness score predictions for any new solvent.
   - The model relies on `model.pkl` and `model_Scaler.pkl`.  
   - It is trained using **Morgan fingerprints** for solvent representation.  

## Usage  

Run `ProductionModel.ipynb` to predict the composite greenness score for a given solvent. Ensure that `model.pkl` and `model_Scaler.pkl` are in the working directory.  
