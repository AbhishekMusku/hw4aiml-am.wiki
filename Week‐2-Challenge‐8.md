# Training the XOR Gate Using a Two-Layer Neural Network

To solve the XOR gate, I used a two-layer feedforward neural network, since a single neuron is not sufficient to learn the XOR function (which is not linearly separable). The network architecture consisted of an input layer with two inputs, a hidden layer with two neurons, and a single output neuron. All neurons used the sigmoid activation function to introduce non-linearity.

## Why a Second Layer is Needed

The XOR gate is not linearly separable, which means there is no straight line (or hyperplane) that can divide the input space into correct output regions using a single neuron. A single-layer perceptron can only learn functions that are linearly separable (like AND, OR, NAND). To overcome this limitation, I added a hidden layer that can learn intermediate nonlinear representations. These hidden neurons transform the input space in such a way that the output neuron can apply a simple linear separation on the transformed space — effectively learning XOR.

## Input Data

The input to the network was the four standard XOR pairs:

```python
X = [[0,0], [0,1], [1,0], [1,1]]
y = [[0], [1], [1], [0]]
```

## Initial Setup

Initially, I randomly initialized the weights and biases for both layers:

- `W1` (shape 2x2): weights from input to hidden layer  
- `b1` (1x2): bias for each hidden neuron  
- `W2` (2x1): weights from hidden layer to output  
- `b2` (1x1): bias for the output neuron  

## Forward Pass

During each training epoch, the model performed a **forward pass**:

```python
z1 = X @ W1 + b1
a1 = sigmoid(z1)

z2 = a1 @ W2 + b2
a2 = sigmoid(z2)
```

## Backpropagation

Then, using **backpropagation**, the model calculated the gradients needed to update weights and biases:

```python
delta2 = (a2 - y) * sigmoid_derivative(a2)
delta1 = (delta2 @ W2.T) * sigmoid_derivative(a1)

dW2 = a1.T @ delta2
db2 = np.sum(delta2, axis=0, keepdims=True)

dW1 = X.T @ delta1
db1 = np.sum(delta1, axis=0, keepdims=True)
```

## Weight and Bias Updates

```python
W2 -= learning_rate * dW2
b2 -= learning_rate * db2
W1 -= learning_rate * dW1
b1 -= learning_rate * db1
```

## Training Outcome

I trained the model for **10,000 epochs** using a learning rate of 0.1. After training, the network correctly produced outputs close to:

```
[0,0] → ~0  
[0,1] → ~1  
[1,0] → ~1  
[1,1] → ~0
```

This result accurately modeled the XOR logic gate.

## Training Visualization

To better understand how the neural network learns to separate the XOR inputs, I created an animated visualization of the **decision boundary evolution** over training.

![XOR Decision Boundary Training GIF](https://github.com/user-attachments/assets/1f4dd2ff-8da0-46ac-a120-3a1a2ada7ba9)

The GIF captures:
- The curved decision boundary (in cyan) that shifts as the weights update
- The input points, with `1`s shown in yellow and `0`s in black
- The loss value decreasing over time, overlaid in the plot title

This visualization confirms that the two-layer network starts with a random, ineffective boundary, but gradually learns to correctly separate the XOR classes as training progresses.


## Conclusion

This experiment clearly demonstrated how adding a hidden layer with nonlinear activation allows the network to learn a non-linearly separable function like XOR. The hidden neurons learned intermediate representations that could not be captured by a single neuron, and the output neuron learned how to combine them to solve the overall problem.


## References

- [A Gentle Introduction to the Sigmoid Function](https://machinelearningmastery.com/a-gentle-introduction-to-sigmoid-function) – Machine Learning Mastery  
- [A Gentle Introduction to Neural Networks](https://www.youtube.com/watch?v=b7oYqAlX_Bo) – YouTube  
- [What is a Neural Network?](https://www.youtube.com/watch?v=aircAruvnKk) – YouTube  
- This explanation and training walkthrough were supported with assistance from ChatGPT (OpenAI), used to debug code, refine explanations, and prepare documentation.