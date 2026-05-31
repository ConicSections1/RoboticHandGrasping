# Robotic Hand Grasp Classification

## Project Overview

This project implements a comprehensive machine learning pipeline for classifying robotic hand grasping patterns. The goal is to predict successful grasp types using pattern recognition and machine learning techniques, comparing multiple algorithms including CNN, Random Forest, MLP, Logistic Regression, and SVM.

**Course:** Pattern Recognition and Machine Learning  
**Objective:** Apply supervised learning methods to real-world robotic grasp data

---

## Dataset

- **Source:** Shadow Robot Dataset
- **File:** `shadow_robot_dataset.csv`
- **Task:** Binary/Multi-class grasp classification

---

## Project Structure

```
RoboticHandGrasping/
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git ignore rules
├── PRML.ipynb                         # Main analysis notebook
├── model_performance_results.csv      # Evaluation metrics
└── saved_params.zip                   # Trained model parameters
```

---

## Requirements

- Python 3.7+
- pandas
- numpy
- scikit-learn
- torch (PyTorch)
- matplotlib
- seaborn
- joblib

**Install dependencies:**
```bash
pip install -r requirements.txt
```

---

## Methodology

### 1. Data Preprocessing
- Load `shadow_robot_dataset.csv`
- Feature scaling and normalization
- Train-test split (80-20)

### 2. Models Implemented
- **Random Forest:** Ensemble method for robust classification
- **Multi-Layer Perceptron (MLP):** Neural network baseline
- **Convolutional Neural Network (CNN):** Deep learning approach
- **Logistic Regression:** Linear baseline
- **Support Vector Machine (SVM):** Maximum margin classifier

### 3. Evaluation Metrics
- Accuracy
- ROC-AUC Score
- Confusion Matrices
- Cross-validation scores

---

## Results

| Model | Accuracy | ROC-AUC |
|:---:|:---:|:---:|
| Random Forest | 0.9782 | 0.9866 |
| MLP | 0.9775 | 0.9655 |
| CNN | 0.9742 | 0.9109 |
| Logistic Regression | 0.9738 | 0.9171 |
| SVM | 0.5395 | 0.2545 |

**Key Finding:** Random Forest outperforms other methods with the highest accuracy and ROC-AUC scores.

---

## Execution Guide

### Step 1: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 2: Run the Notebook
```bash
jupyter notebook PRML.ipynb
```

### Step 3: Pipeline Stages
1. **Data Loading:** Import and explore dataset
2. **Preprocessing:** Feature scaling and normalization
3. **Model Training:** Train all 5 models (CNN supports ~1000 epochs with GPU)
4. **Evaluation:** Generate results and confusion matrices
5. **Analysis:** Compare model performance

### Step 4: View Results
- Check `model_performance_results.csv` for detailed metrics
- Review confusion matrices in notebook
- Load `saved_params.zip` for pre-trained model parameters

---

## Key Features

✓ Multi-model comparison  
✓ CNN support with GPU acceleration  
✓ Comprehensive evaluation metrics  
✓ Reproducible results with saved parameters  
✓ Detailed visualization and analysis  

---

## Author

**ConicSections1**  
Pattern Recognition and Machine Learning Course Project

---

## Presentation

[Project Presentation](https://docs.google.com/presentation/d/1k-cHL61QVZ-tD5zPl2iwG9YB0JI24UD1/edit?slide=id.p1#slide=id.p1)

---

## License

This project is provided as-is for educational purposes.

---

## Notes

- GPU acceleration recommended for CNN training (up to 1000 epochs)
- Results may vary slightly due to random initialization
- Ensure `shadow_robot_dataset.csv` is in the root directory before running
