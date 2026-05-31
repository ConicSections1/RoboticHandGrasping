# PRML_Project
README.md Content
**Project:** Robotic Grasp Classification
**Requirements:** `pandas`, `numpy`, `scikit-learn`, `torch`, `matplotlib`, `seaborn`, `joblib`.
**Execution:** 
1. Load `shadow_robot_dataset.csv`.
2. Run Preprocessing to scale features.
3. Train models (CNN supports 1000 epochs with GPU).
4. Evaluate via `results_df` and Confusion Matrices.

## 3. Numerical Evaluation Results
| Model | Accuracy | ROC-AUC |
| :--- | :--- | :--- |
| Random Forest | 0.9782 | 0.9866 |
| MLP | 0.9775 | 0.9655 |
| CNN | 0.9742 | 0.9109 |
| Logistic Reg | 0.9738 | 0.9171 |
| SVM | 0.5395 | 0.2545 |

**presentation link** https://docs.google.com/presentation/d/1k-cHL61QVZ-tD5zPl2iwG9YB0JI24UD1/edit?slide=id.p1#slide=id.p1
