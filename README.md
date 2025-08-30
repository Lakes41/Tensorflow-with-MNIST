# Deep Neural Network for MNIST Classification

This project implements a deep neural network to classify handwritten digits from the famous MNIST dataset. The goal is to achieve a classification accuracy of at least 97%.

## Dataset

The MNIST dataset contains 70,000 images of handwritten digits (0-9). Each image is a grayscale image of 28x28 pixels. The dataset is split into 60,000 training images and 10,000 testing images.

## Model Architecture

The model is a sequential neural network built using TensorFlow's Keras API. The architecture is as follows:

-   **Input Layer**: Flattens the 28x28 images into a vector of 784 elements.
-   **Hidden Layer 1**: A dense layer with 500 neurons and ReLU activation.
-   **Hidden Layer 2**: A dense layer with 500 neurons and ReLU activation.
-   **Output Layer**: A dense layer with 10 neurons (one for each digit) and a softmax activation function.

## Results

The model was trained for 10 epochs and achieved the following results on the test set:

-   **Test Loss**: 0.09
-   **Test Accuracy**: 98.04%

This result successfully meets the project's goal of over 97% accuracy.

## How to Run

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    ```
2.  **Install the dependencies:**
    ```bash
    pip install numpy tensorflow tensorflow-datasets jupyter
    ```
3.  **Run the Jupyter notebook:**
    ```bash
    jupyter notebook main.ipynb
    ```
