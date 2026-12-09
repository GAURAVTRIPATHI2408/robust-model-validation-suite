Robust Model Validation Suite with Regularization Experiments

About This Project

This project builds and evaluates neural network models using different regularization techniques to reduce overfitting and improve model generalization.

Objective

To compare a baseline neural network with Dropout and L2 regularization models.

Dataset

Breast Cancer Wisconsin Dataset from Scikit-learn.

- Total Records: 569
- Total Features: 30
- Problem Type: Binary Classification
- Classes: Malignant and Benign

Technologies Used

- Python
- TensorFlow
- Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

Data Preprocessing

1. Dataset loading
2. Training, validation and testing split
3. Feature scaling using StandardScaler
4. Avoided data leakage by fitting the scaler only on training data

Models Implemented

1. Baseline Neural Network

- Dense layer: 64 neurons
- Dense layer: 32 neurons
- Output: Sigmoid

2. Dropout Regularization

- Dropout rates: 0.3 and 0.2
- Helps reduce overfitting.

3. L2 Regularization

- L2 strength: 0.001
- Controls large model weights.

Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Training and Validation Loss

Project Files

- "Robust_Model_Validation_Suite.ipynb" — Complete notebook.
- "final_assignment_report.txt" — Experiment report.

How to Run

1. Open the notebook in Google Colab.
2. Run the notebook cells in sequence.
3. Review the learning curves and evaluation metrics.

Conclusion

This project compares three neural network models and explores the effect of Dropout and L2 regularization on model generalization.

Project Topic: Build a Robust Model Validation Suite with Regularization Experiments.
