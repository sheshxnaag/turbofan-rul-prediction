# Turbofan Engine Remaining Useful Life Prediction
 
Predicting how many flight cycles a jet engine has left before failure, using NASA's C-MAPSS simulated sensor data (subset FD001).
 
## Data
 
- 100 training engines, each run until failure
- 100 test engines, cut off before failure
- One operating condition, one fault mode (high-pressure compressor degradation)
- Download: [NASA Open Data Portal](https://data.nasa.gov/docs/legacy/CMAPSSData.zip) or [Zenodo](https://zenodo.org/records/15346912)
 
Place the `.txt` files in a `data/` folder.
 
## Method
 
1. **Target:** RUL = last cycle of the engine minus current cycle, capped at 125.
2. **Cleaning:** removed seven flat or near-flat sensors (s1, s5, s6, s10, s16, s18, s19) and the three operating settings.
3. **Features:** the 14 remaining sensors, plus the rolling mean and standard deviation of each over the last 50 cycles.
4. **Validation:** 5-fold cross-validation split by engine, so no engine appears in both training and validation.
5. **Models:** Linear Regression, Random Forest and XGBoost.
 
## Results
 
Cross-validation RMSE in cycles (lower is better):
 
| Model | Raw sensors | With 50-cycle rolling features |
|---|---|---|
| Linear Regression | 21.63 | 19.15 |
| Random Forest | 18.73 | 15.46 |
| XGBoost | 18.56 | **14.61** |
 
Final XGBoost model on the test set (prediction at each engine's last cycle, true RUL capped at 125):
 
| Metric | Value |
|---|---|
| RMSE | **14.98** |
| NASA asymmetric score | 507.7 |
 
![Predicted vs actual RUL](pred_vs_actual.png)
 
- Predictions are close when engines are near failure.
- The model often overestimates RUL in the middle range, which is the riskier error for maintenance.
 
## Important sensors
 
![Feature importance](importance.png)
 
The top features are s11 (static pressure at the compressor outlet), s4 (low-pressure turbine outlet temperature) and s12 (ratio of fuel flow to compressor pressure). This is consistent with a compressor degradation fault.
 
## Limitations
 
- Simulated data, and only the simplest subset (FD001).
- Some test engines have fewer than 50 cycles, so their rolling features use a shorter history.
- 50 was the largest window tried, and scores were still improving.
- Capping RUL at 125 affects the scores, so compare only with work that evaluates the same way.
 
## How to run
 
```
pip install -r requirements.txt
```
 
Open `01_explore.ipynb` and select **Run All**.
 
## Next steps
 
- LSTM on raw sensor sequences
- Extend to FD002–FD004
