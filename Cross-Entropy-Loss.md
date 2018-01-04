https://rdipietro.github.io/friendly-intro-to-cross-entropy-loss/

When we develop a model for probabilistic classification, we aim to map the model's inputs to probabilistic predictions, and we often train our model by incrementally adjusting the model's parameters so that our predictions get closer and closer to ground-truth probabilities. 

Let's focus on models that assume that classes are mutually exclusive. During training, we might put in an image of a landscape, and we hope that our model produces predictions that are close to the ground-truth class probabilities y=(1.0,0.0,0.0). If our model predicts a different distribution, say y^=(0.4,0.1,0.5), then we'd like to nudge the parameters so that y^ gets closer to y. How should we measure the difference between y^ and y?

Cross-entropy loss, or log loss, measures the performance of a classification model whose output is a probability value between 0 and 1. Cross-entropy loss increases as the predicted probability diverges from the actual label. So predicting a probability of .012 when the actual observation label is 1 would be bad and result in a high loss value. A perfect model would have a log loss of 0.

### Math

In binary classification, where the number of classes M equals 2, cross-entropy can be calculated as:

<a href="https://www.codecogs.com/eqnedit.php?latex=-{(y\log(p)&space;&plus;&space;(1&space;-&space;y)\log(1&space;-&space;p))}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?-{(y\log(p)&space;&plus;&space;(1&space;-&space;y)\log(1&space;-&space;p))}" title="-{(y\log(p) + (1 - y)\log(1 - p))}" /></a>

If M>2 (i.e. multiclass classification), we calculate a separate loss for each class label per observation and sum the result.

<a href="https://www.codecogs.com/eqnedit.php?latex=-\sum_{c=1}^My_{o,c}\log(p_{o,c})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?-\sum_{c=1}^My_{o,c}\log(p_{o,c})" title="-\sum_{c=1}^My_{o,c}\log(p_{o,c})" /></a>

>Note

* >M - number of classes (dog, cat, fish)
* >log - the natural log
* >y - binary indicator (0 or 1) if class label c is the correct classification for observation o
* >p - predicted probability observation o is of class c