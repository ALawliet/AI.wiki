Welcome to the AI wiki!

# Types of Problems

- Classification
  - cat or not 
- Prediction (Regression)
- Ranking
  - search engines
  - email search
  - file systems
- Optimization and control
  - broker execution
  - ad networks
  - dynamic pricing

# Fields
- CV
- NLP
- Recommender systems

# Evaluation Metrics
- accuracy scores
- F-score: precision, recall
- confusion matrix
- classification report

# Algos
- https://www.youtube.com/watch?v=9PBqqx38WeI&ab_channel=CassieKozyrkov
- https://www.obviously.ai/post/how-to-choose-the-right-ai-model-for-your-application
- https://blog.bigml.com/2016/09/28/logistic-regression-versus-decision-trees/
- https://www.displayr.com/decision-trees-are-usually-better-than-logistic-regression/

## k-Means 
- unsupervised, classification (clustering)
- problems: birds of a feather flock together, put like things together; divide sports teams for beer pong; detect anomalies or find things that are unusual 
- k is how many clusters, "Means" is the method like centroids
- sprinkle labels -> pick centroid -> give each point a color based on closest centroid -> repeat until it doesn't change
- try it first if: you've got no labels; you want to split your instances into groups (clustering, segmentation)

## k-NN
- supervised, classification
- problem: classify someone's job based on where they sit whether near the workers or managers
- try it first if: you've got labels, requires a tall-skinny data set (suffers from course of dimensionality where lonely data points are punished): many instances + few features; need fast model updates; local structure is key; storing and querying the whole training set is easy

## SVM
- supervised, classification (clustering)
- building walls in your data
- problem: city planning to separate historical and modern buildings with a boundary
- perceptron: stop when we get a line that fits
- maximal margin: the highway, pick the best line that has the biggest margin of separation
- support vector classifier: when the data can't be linearly separated, the support vectors are the important points that when removed strongly change the line, we add a cost/tax when there are violations
- support vector machine: kernel trick, we need to punch a hole in space to find a hyperplane
- try it first if: you've got binary labels; need flexible boundary shape, not just linear; moderate scale

## Decision Tree
- supervised, prediction
- problem: movie recommendations
- prone to overfitting, so you should prune the tree to reduce too many levels and nodes
- try it first if  you've got labels; want whitebox easy-to-read model by humans; if-this-then-that seems like a promising structure
- also good for data mining and analytics to be inspired by data and find things to explore
- bagging (boosted aggregation): randomly select several subsamples of data, make a tree per collection, let each tree vote on your answer; it might even also lead to better performance because you can parallelize the trees; sequential trees
- random forests: lots of trees, bagging (but only width, not length) + for each tree randomly select a different subset of features; great for data mining where popular features that crop up in the trees are worth pursuing; independent trees
- ensembles: build lots of different models and let each one vote on a new instance; won the Netflix Prize but it wasn't used because it was too much a PITA in production
- threshold is more important than value = if a movie is longer than x, recommend it

## Naive Bayes
```
P(cat | evidence) = (P(evidence | cat) * P(cat)) / P(evidence)
```
- supervised, classification
- assumes features are all independent that they have nothing to do with each other
- try it first if: you have category labels; categorical features; many features (e.g text); need code to be simple 
- less naive bayes: posterior = (likelihood * prior) / evidence 
- problem: in a world where B, what is the probability of A?

## Linear Regression
- supervised, prediction
- finding columns and what to multiply by, then we add them all up to spit out a prediction
- it's been around forever but in ML, it's about splitting data, seeing if we can fit a line, that can be applied to the next piece of data, only possible recently due to enough data and compute
- problems: fitting line for data given known xyz parameters outputs a numeral answer: dosage, dollar amount (real estate prices), calorie count in a smoothie
- try it first if: have numerical labels
- value of a feature is more meaningful than just a threshold (unlike decision trees) = the longer the movie then more she will like it; more fat/protein/carbs then more calories
- draw a lane or a plane with n dimensions
- minimize RMSE (what it does backwards: error -> square -> mean -> root)

## Logistic Regression
- supervised, classification: binary or multi-class (multinomial)
- sigmoid function
- try it first if: you've got binary (or more) labels; diminishing returns to changes in feature values; want to do ranking or get probabilities as the output labels
- problems: hours studied to pass/fail; recommend/serve the user song they are most likely to listen to next with a probability assigned
- also outputs coefficients on how much a feature led to a classification
- highly used for click-thru rate, especially at Google

## Neural Networks / Deep Learning
- deep learning: NN with more than 1 layer
- weighted sum -> activation function to add linearity so you can't just collapse the weighted sums -> throughout hidden layers
- activation functions
  - sigmoid
  - ReLU (most popular): if output wsum if above the number keep whole thing, else drop the whole thing
- backprop makes optimizing weights not take forever; it does forward prop then feeds the error back to adjust the weights
- try it first if: simple methods will fail, e.g. in applications like: image recognition, speech recognition, language translation; you expect complicated relationships between features and labels; best at fitting, more effort and resources to train; harder to debug; best at overfitting; let you exploit complex structure in data, e.g. edges and shapes automatically
- CNN (CV)
- RNN (NLP)
  - trouble with handling long texts because by the end they forget what's at the beginning 
  - process words sequentially (word order matters) so they are hard to train
- transformers
  - for NLP work better than RNN because they can be parallelized to scale due to 
    - positional encodings where you store the word order with the data so it's not sequential
    - attention: heatmaps there are words that are more important 
    - self-attention: understand a word in the context around it 
  - ex: GPT-3, BERT

