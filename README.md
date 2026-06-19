# Optimizers and Regularization Case Study

This repository contains a comprehensive case study on training dynamics, exploring the impact of various optimization algorithms and regularization techniques on the performance of deep neural networks.

## Objectives

The primary goal of this project is to investigate how different optimizers and regularization strategies affect the convergence speed, generalization performance, and computational efficiency of a Convolutional Neural Network (CNN) trained on the CIFAR-10 dataset.

The case study is divided into two main parts:
1. **Training Dynamics and Optimizers:** Comparing Stochastic Gradient Descent (SGD) and Adam optimizer under different regularization settings (None, Dropout, Weight Decay).
2. **Dropout Rate Sensitivity:** Investigating the effect of varying dropout rates (0.0, 0.2, 0.5, 0.7) on model generalization.

## Project Structure

*   [`training-dynamics-case-study.ipynb`](training-dynamics-case-study.ipynb): Jupyter Notebook containing the main experiments comparing SGD and Adam with different regularization techniques.
*   [`dropout-rate-sensitivity.ipynb`](dropout-rate-sensitivity.ipynb): Jupyter Notebook exploring the sensitivity of the model to different dropout rates.
*   `B_G01_Final_Project_Report.docx`: The final project report detailing the methodology, results, and conclusions of the case study.
*   `requirements.txt`: List of Python dependencies required to run the notebooks.

## Experimental Design

### 1. Training Dynamics Study
Six configurations are evaluated using a consistent CNN architecture and training procedure:
*   **E1:** SGD without regularization
*   **E2:** SGD with Dropout
*   **E3:** SGD with Weight Decay (L2 Regularization)
*   **E4:** Adam without regularization
*   **E5:** Adam with Dropout
*   **E6:** Adam with Weight Decay

### 2. Dropout Sensitivity Study
Four configurations using the Adam optimizer:
*   **D0:** Dropout = 0.0
*   **D1:** Dropout = 0.2
*   **D2:** Dropout = 0.5
*   **D3:** Dropout = 0.7

## Requirements

To run the notebooks, you will need a Python environment with the required libraries. It is recommended to use a virtual environment.

```bash
pip install -r requirements.txt
```

### Key Dependencies:
*   PyTorch
*   Torchvision
*   NumPy
*   Pandas
*   Matplotlib
*   Scikit-learn

## Usage

1.  Clone this repository.
2.  Install the required dependencies using `pip install -r requirements.txt`.
3.  Launch Jupyter Notebook or JupyterLab.
4.  Open and run the cells in `training-dynamics-case-study.ipynb` and `dropout-rate-sensitivity.ipynb`. The notebooks will automatically download the CIFAR-10 dataset (if not already present) into a `data/` directory.

## Results

Detailed results, visualizations (training/validation loss and accuracy curves), and in-depth analysis are available within the respective Jupyter notebooks and the accompanying report (`B_G01_Final_Project_Report.docx`).
