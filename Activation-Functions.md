Perceptron
- add weights (w) to adjust the input
- add bias (b) a.k.a. offset a.k.a. threshold for majority effect in case w=0

`Inputs (x1, x2) (w1 + b, w2 + b) -> Neuron f(X) -> Output (y)`
```
= xw + b
z = xw + b = "a tensor"
f(z) = F(Z) = X = activation function
```
### Activation Functions
https://en.wikipedia.org/wiki/Activation_function
- step function
  - output 0 or 1
  - very "strong" so small changes aren't reflected
- sigmoid function
  - a smoother line than a step function
  - `f(z) = 1 / 1 + e^(-z)`
  - between 0 and 1
- hyperbolic tangent 
  - `tanh(z) = sinhx / coshx`
  - between -1 and 1
- rectified linear unit (ReLu)
  - `max(0, z)`
  - if it's less than 0 treat it as 0, else output the actual value
  - found to have very good performance, especially when dealing with the issue of vanishing gradient
  - default to ReLu due to its overall good performance
  - "leaky" ReLu is a popular alternative

![](https://scikit-learn.org/stable/_images/multilayerperceptron_network.png)
