# Training a NAND Gate with a Single Neuron

To train the NAND gate using a single neuron, I implemented a simple perceptron model — just one neuron with two inputs and a sigmoid activation function. The input space consisted of all possible binary pairs:

```python
X = [[0, 0], [0, 1], [1, 0], [1, 1]]
y = [[1], [1], [1], [0]]  # NAND outputs
```

The neuron starts by initializing two weights and a bias, all randomly assigned:

```python
weights = np.random.randn(2, 1)
bias = np.random.randn(1)
```

## Forward Pass

During each training epoch, the neuron performs a forward pass:

1. It calculates a linear combination of inputs:

   ```
   z = w1 * x1 + w2 * x2 + b
   ```

2. Passes this `z` through the sigmoid activation function:

   ```
   sigmoid(z) = 1 / (1 + e^(-z))
   ```

   This ensures the output is squashed between 0 and 1.

## Loss Calculation

The model compares the predicted output to the target using mean squared error (MSE):

```
loss = mean((y_true - y_pred)^2)
```

## Backpropagation and Weight Update

Then comes backpropagation:

- Compute the error:
  ```
  error = y - output
  ```
- Multiply it by the derivative of the sigmoid:
  ```
  sigmoid_derivative(output) = output * (1 - output)
  ```
- Compute the adjustment:
  ```
  adjustment = error * sigmoid_derivative(output)
  ```
- Update weights and bias using gradient descent:

```python
weights += learning_rate * np.dot(X.T, adjustment)
bias += learning_rate * np.sum(adjustment)
```

## Training Result

This entire process was repeated for **10,000 epochs**. Over time, the weights and bias converged to values that correctly separated the inputs. The final decision boundary was a straight line, and it perfectly classified [1,1] as 0, and all other inputs as 1.

Final sigmoid outputs:

```
[0,0] → 0.9997 → 1  
[0,1] → 0.9443 → 1  
[1,0] → 0.9443 → 1  
[1,1] → 0.0662 → 0
```

Even before thresholding, the neuron confidently separated the classes. The learned weights and bias formed a linear boundary:

```
x2 = -(w1 / w2) * x1 - (b / w2)
```

This line separates the input space such that [1,1] is isolated from the rest, confirming that NAND is linearly separable and can be learned by a single-layer sigmoid neuron.

![NAND_9999](https://github.com/user-attachments/assets/6122cc6d-d77b-4bda-bcc7-171ccf25d969)

In the plot:
- Yellow points represent inputs where the output is 1
- The black point corresponds to input [1,1], which the neuron correctly classified as 0
- The blue line acts as the learned decision boundary that separates class 0 from class 1

This visual confirms that the NAND gate is linearly separable and that a single neuron with sigmoid activation is sufficient to learn it.

## References

- [A Gentle Introduction to the Sigmoid Function](https://machinelearningmastery.com/a-gentle-introduction-to-sigmoid-function) – Machine Learning Mastery  
- [A Gentle Introduction to Neural Networks](https://www.youtube.com/watch?v=b7oYqAlX_Bo) – YouTube  
- [What is a Neural Network?](https://www.youtube.com/watch?v=aircAruvnKk) – YouTube  
- This explanation and training walkthrough were supported with assistance from ChatGPT (OpenAI), used to debug code, refine explanations, and prepare documentation.

