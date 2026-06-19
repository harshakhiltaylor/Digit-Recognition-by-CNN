# Convolutional Neural Network (CNN) for Digit Recognition

This repository contains a Jupyter Notebook implementing a Convolutional Neural Network (CNN) to classify handwritten digits from the MNIST dataset. The project is built using **TensorFlow 2.x** and **Keras**, achieving a validation/test accuracy of **~98.9%**.

## 📂 Project Structure

```
CNN-Digit-Recognition/
├── Digits_Recognition_CNN (1).ipynb   # Jupyter Notebook containing the full pipeline
└── README.md                         # Project documentation (this file)
```

---

##  Dataset: MNIST

The model is trained on the classic **MNIST dataset**, which consists of:
*   **60,000** training grayscale images of handwritten digits (0–9)
*   **10,000** testing grayscale images
*   Each image is **28x28 pixels** (1 channel)
*   Labels represent digits from `0` to `9`

---

##  Model Architecture

The neural network utilizes a sequential CNN design tailored for image classification:

1.  **Convolutional Layer 2D**: 8 filters, $5 \times 5$ kernel size, ReLU activation, input shape `(28, 28, 1)`.
2.  **MaxPooling Layer 2D**: $2 \times 2$ pool size, stride 2.
3.  **Convolutional Layer 2D**: 16 filters, $5 \times 5$ kernel size, ReLU activation.
4.  **MaxPooling Layer 2D**: $2 \times 2$ pool size, stride 2.
5.  **Flatten**: Flattens the 3D output to 1D vector.
6.  **Dense (Fully Connected)**: 128 hidden units, ReLU activation.
7.  **Dropout**: 20% dropout rate to mitigate overfitting.
8.  **Dense (Output)**: 10 output units, Softmax activation (one for each digit class).

```
Total Parameters: 37,610 (All Trainable)
```

---

## ⚙️ Training Configurations

*   **Optimizer**: Adam (learning rate = `0.001`)
*   **Loss Function**: Sparse Categorical Crossentropy
*   **Metrics**: Accuracy
*   **Epochs**: 10
*   **Callbacks**: TensorBoard callback configured for tracking metrics

### Final Performance metrics:
*   **Validation Loss**: `~0.0397`
*   **Validation Accuracy**: `~98.92%`

---

##  Visualizations Included

The Jupyter Notebook provides detailed matplotlib and seaborn plots to inspect dataset features and model behaviors:
1.  **Data Inspection**: Grayscale visualizations of individual digit matrices and a $5 \times 5$ sample grid.
2.  **Learning Curves**: Plots of training vs. validation loss and training vs. validation accuracy across epochs.
3.  **Prediction Inspection**: A large $14 \times 14$ grid showcasing predicted digit labels on the test set, highlighted in green (correct predictions) and red (incorrect predictions).
4.  **Confusion Matrix**: A heatmap representation displaying true vs. predicted digits to evaluate which digits the network is most likely to confuse.

---

##  How to Run the Notebook

### Prerequisites

Make sure you have python installed along with the following packages:
```bash
pip install tensorflow matplotlib seaborn pandas numpy notebook
```

### Running Locally

1. Clone or download this repository.
2. Navigate to the project directory:
   ```bash
   cd CNN-Digit-Recognition
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open [Digits_Recognition_CNN](Digits_Recognition_CNN.ipynb) and run the cells sequentially.
