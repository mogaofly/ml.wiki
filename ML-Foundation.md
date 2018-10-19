# Train, Validation and Test Sets
* **Training Dataset**: The sample of data used to fit the model.
* **Validation Dataset**: The sample of data used to provide an unbiased evaluation of a model fit on the training dataset while tuning model hyperparameters. The evaluation becomes more biased as skill on the validation dataset is incorporated into the model configuration.
* **Test Dataset**: The sample of data used to provide an unbiased evaluation of a final model fit on the training dataset. The test set is generally what is used to evaluate competing models. The test set is generally well curated. It contains carefully sampled data that spans the various classes that the model would face, when used in the real world.

# Types of “Learning”
* **Supervised Learning**
In supervised learning, we are given a data set and already know what our correct output should look like, having the idea that there is a relationship between the input and the output. Supervised learning problems are categorized into "regression" and "classification" problems. 

  * In a **regression** problem, we are trying to predict results within a continuous output, meaning that we are trying to map input variables to some continuous function. 
  * In a **classification** problem, we are instead trying to predict results in a discrete output. In other words, we are trying to map input variables into discrete categories.

* **Unsupervised Learning**
Unsupervised learning allows us to approach problems with little or no idea what our results should look like. We can derive structure from data where we don't necessarily know the effect of the variables. We can derive this structure by clustering the data based on relationships among the variables in the data. With unsupervised learning there is no feedback based on the prediction results. A few classic problems solved through unsupervised learning methods are: 
  * **Clustering**. Given a certain similarity criteria, find which items are more similar to one another.
  * **Association**. Categorize objects into buckets based on some relationship, so that the presence of one object in a bucket predicts the presence of another. For example, the “people who bought… also bought…” recommendation problem
  * **Anomaly detection**. Identifying unexpected patterns in data that need to be flagged and handled. Standard applications are fraud detection and health monitoring for complex systems.

* **Semi-supervised Learning**
This is a hybrid between supervised and unsupervised learning, where the algorithm requires some training data, but a lot less than in the case of supervised learning (possibly an order of magnitude less). Algorithms could be extensions of methods used in either supervised and unsupervised learning — classification, regression, clustering, anomaly detection etc.

* **Reinforcement Learning**
Here the algorithm starts with a limited set of data and learns as it gets more feedback about its predictions over time.

# Cost Function
We can measure the accuracy of our hypothesis function by using a cost function. This takes an average difference (actually a fancier version of an average) of all the results of the hypothesis with inputs from x's and the actual output y's.