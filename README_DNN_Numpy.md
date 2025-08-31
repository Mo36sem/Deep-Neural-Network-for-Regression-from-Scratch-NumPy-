# Deep Neural Network for Regression from Scratch (NumPy)

This project implements a fully connected deep neural network (DNN) for regression tasks using only NumPy. The goal is to build and train a neural network from scratch — without deep learning frameworks — to predict continuous values.

## 🎯 Objective

- Create a neural network with multiple hidden layers using ReLU activation.
- Implement forward and backward propagation manually.
- Use the Sum Squared Error (SSE) as the loss function.
- Train the network using gradient descent.
- Evaluate performance using Mean Squared Error (MSE) and R-squared metrics.

## 🧠 Architecture

- **Input Layer**: Receives features from the dataset.
- **Hidden Layers**: Configurable depth and width with ReLU activation.
- **Output Layer**: Linear activation for regression output.
- **Loss Function**: Sum Squared Error (SSE)
- **Optimizer**: Gradient Descent (manually implemented)

## 🔧 Features Implemented

- `relu()` and `relu_derivative()` for activation
- `linear_activation()` for output
- `sum_squared_error_loss()` and its derivative
- `forward_propagation()` and `backward_propagation()` from scratch
- Training loop with weight and bias updates

## 📊 Dataset Options

The model can be trained on real-world or synthetic regression datasets. Some examples include:
- Boston Housing Prices
- California Housing Prices
- Auto MPG Dataset
- Concrete Compressive Strength
- Bike Sharing Demand
- Air Quality Dataset

## 📈 Evaluation Metrics

- **MSE (Mean Squared Error)**
- **R² (R-squared Score)**

## ⚙️ Hyperparameter Tuning

You can experiment with:
- Number of hidden layers and neurons
- Learning rate
- Number of epochs

The results of these experiments are summarized in a short report included in the notebook.

## 📁 Files

- `dnn_numpy_regression.ipynb`: Full implementation and training of the network
- `README.md`: This file

## 📌 Notes

This project is designed for educational purposes to help understand how neural networks work internally — especially for regression problems.

