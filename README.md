
# Green Solvent Prediction  

This repository contains the model and data files for predicting solvent sustainability based on the GlaxoSmithKline (GSK) Solvent Sustainability Guide. Solvent sustainability is quantified using the Composite Greenness Score (G-Score), which incorporates Environment, Health, Safety, and Waste (EHSW) considerations and Life Cycle Assessment (LCA) factors.
  

## Repository Contents  

1. **GSK_data.csv**: This csv file contains the GSK-based Composite Greenness Score (G-Score) data for 154 solvents.  
2. **ProductionModel.ipynb**: A Jupyter Notebook script for making composite greenness score predictions for any new solvent.
   - The model relies on `model.pkl` and `model_scaler.pkl`.  
   - It is trained using **Morgan fingerprints** for solvent representation.
3. **CandidateSets**: A folder containing greener replacements for the target undesirable solvent, ranked based on Hansen Solubility Parameter based Relative Energy Difference (RED) along with ML predicted G-Scores. A lower RED value indicates greater similarity to the target solvent, and a higher G-Score indicates a more sustainable solvent.
   - Each alternative is labeled as “high-fidelity RED” (based on experimental HSPs) or “low-fidelity RED” (based on estimated HSPs), serving as an indicator of HSP-derived confidence and to caution against potential inaccuracies associated with lower-fidelity data.
4. **GreenSolventDB**: A folder containing machine learning-predicted Greenness Scores (G-Scores) for two solvent pools: a 10,000-compound candidate pool and a 1,200-compound candidate pool.

## Usage  

Run `ProductionModel.ipynb` to predict the composite greenness score for a given solvent. Ensure that `model.pkl` and `model_scaler.pkl` are in the working directory.  
