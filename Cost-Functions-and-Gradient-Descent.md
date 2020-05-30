tldr:
cost function use `quadratic` or `cross entropy` (for multi-class classification)
gradient descent use `Adam`

after we get y^ we need to update the weights and biases by comparing it to the real values of the label
this is turning the training data set during the fitting/training of the model
to minimize the cost model

cost function (loss function) must be an average so it can output a single value
how far it is from the true value

keep track of it and during training the cost goes down down down until it converges to a min cost value

```
y is true value
a is neuron's prediction
w*x + b = z
sigmoid(z) = a
```

most common is quadratic cost function which is basically root mean square adapted for multi-dimensional data
it's just the diff between real values y(x) against predicted values a(x)

`C = 1/2n sum(x) ||y(x) - a^L(x)||^2`

`C(W, B, S^r, E^r)1`

where a(x) holds the W=weights and B=biases
where L is the last layer and L-1 is the one before

1/2n to take the average
square to keep everything positive and punish large errors
min cost of one `U` n=1
we solve for the min cost function `/\/\/\/\` of an n-dimensional weights is use stochastics -> gradient descent
smaller step sizes take longer to find minimum, larger step sizes overshoot min, so use adaptive gradient descent where we take smaller steps as we get closer (Adam optimizer)

Adam is most popular/best performing gradient descent

for multi-class classification often use cross entropy loss function instead of quadratic to have a probability distribution for each class
adapts to use
uses best formula for binary
and best formula for M number of classes > 2

for each layer compute:
```
Z^L=W^La^L-1+b^L
a^L = sigmoid(z^L)
C_0(...)=(a^L-y)^2
```