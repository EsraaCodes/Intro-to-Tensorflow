# TensorFlow Fundamentals: Tensors, Operations & Gradients

This project is a comprehensive hands-on demo of TensorFlow covering tensors, variables, constants, operations, broadcasting, gradients, and basic neural network computations. It is designed for beginners learning TensorFlow and Python for machine learning.

---

## Project Overview

This project demonstrates:

1. TensorFlow Tensors – Creating constants and variables.  
2. Tensor Operations – Addition, subtraction, multiplication, division, min/max, absolute, logarithms, exponentials.  
3. Broadcasting and Reductions – Using `tf.reduce_sum` and `tf.reduce_mean`.  
4. Matrix Multiplication – Neural network style computations with input and weight matrices.  
5. Element-wise Multiplication – Examples with image scaling and attention mechanisms.  
6. Gradient Computation – Using `tf.GradientTape` to compute derivatives automatically.  
7. Forward Propagation – Implementing weighted sums and activation functions (Sigmoid, ReLU, Tanh).  
8. TensorFlow vs NumPy Benchmarking – Comparing matrix multiplication performance.  

---

## Technologies Used

- Python 3.x  
- TensorFlow 2.x  
- NumPy  
- Matplotlib (optional, for visualization)  

---

## Key Concepts Covered

### 1. Constants and Variables
- `tf.constant` – Immutable tensor  
- `tf.Variable` – Mutable tensor  
- Update variable values dynamically  

### 2. Tensor Operations
- Arithmetic: `tf.add`, `tf.subtract`, `tf.multiply`, `tf.divide`  
- Element-wise: `tf.minimum`, `tf.maximum`, `tf.abs`  
- Logarithms and exponentials with type casting  

### 3. Broadcasting and Reductions
- Automatic broadcasting during operations  
- Summation and mean along axes using `tf.reduce_sum` and `tf.reduce_mean`  

### 4. Matrix Multiplication
- Input × Weights → Neural network layer output  
- Implemented with `tf.matmul`  

### 5. Element-wise Multiplication Examples
- Scaling image pixel values  
- Applying attention weights to sequence embeddings  

### 6. Gradient Computation
- Automatic differentiation with `tf.GradientTape()`  
- Compute derivatives for any function of TensorFlow variables  

### 7. Forward Propagation + Activation Functions
- Weighted sum + bias  
- Sigmoid, ReLU, Tanh  
- Forward propagation function that dynamically selects the activation  

### 8. TensorFlow vs NumPy Benchmark
- Compare CPU performance of matrix multiplication  
- Demonstrates TensorFlow optimizations for large-scale computations  

---

## Usage

1. **Clone the repository**:

```bash
git clone https://github.com/your-username/tensorflow-fundamentals.git
cd tensorflow-fundamentals
```

2. **Install dependencies**:
``` bash
pip install tensorflow numpy matplotlib
```
3. **Run the demo script:**:
``` bash
python intro-to-tensorflow.py
```
- You will see examples of constants, variables, tensor operations, broadcasting, matrix multiplication, gradients, and forward propagation with different activation functions.

## Learning Outcomes

By completing this project, you will be able to:

- Create and manipulate TensorFlow tensors
- Understand the differences between constants and variables
- Apply tensor arithmetic and broadcasting
- Perform matrix multiplication for neural network layers
- Apply element-wise operations to images and sequences
- Compute gradients automatically
- Implement forward propagation with activation functions
- Compare TensorFlow and NumPy performance for large computations

---

## Notes

- TensorFlow 1.x placeholders and sessions are legacy concepts; this project focuses on **TensorFlow 2.x with eager execution**.
- GPU support can accelerate tensor operations significantly.
- Ideal for beginners transitioning from **NumPy to TensorFlow**.

---

## License

This project is open for **educational purposes** and learning.

---

✨ Happy Learning & TensorFlow-ing! ✨

