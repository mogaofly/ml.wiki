# Train, Validation and Test Sets
* **Training Dataset**: The sample of data used to fit the model.
* **Validation Dataset**: The sample of data used to provide an unbiased evaluation of a model fit on the training dataset while tuning model hyperparameters. The evaluation becomes more biased as skill on the validation dataset is incorporated into the model configuration.
* **Test Dataset**: The sample of data used to provide an unbiased evaluation of a final model fit on the training dataset. The test set is generally what is used to evaluate competing models. The test set is generally well curated. It contains carefully sampled data that spans the various classes that the model would face, when used in the real world.

# Types of “Learning”
* **Supervised Learning**
This is a type of learning where an algorithm needs to see a lot of labeled data examples — data that is comprised of both inputs and the corresponding output, in order to work. Two classic problems solved through supervised learning are:
  * **Regression** is a statistical method that determines the relationship between the independent variables (the data you already have) and the dependent variable whose value you’re looking to predict).
  * **Classification**. Identifying which category an entity belongs to out of a given set of categories.

* **Unsupervised Learning**
In unsupervised learning the algorithm tries to identify patterns in the data without the need to tag the data set with the desired outcome. The data is “unlabeled” — it just “is”, without any meaningful label attached to it. A few classic problems solved through unsupervised learning methods are: 
  * **Clustering**. Given a certain similarity criteria, find which items are more similar to one another.
  * **Association**. Categorize objects into buckets based on some relationship, so that the presence of one object in a bucket predicts the presence of another. For example, the “people who bought… also bought…” recommendation problem
  * **Anomaly detection**. Identifying unexpected patterns in data that need to be flagged and handled. Standard applications are fraud detection and health monitoring for complex systems.

* **Semi-supervised Learning**
This is a hybrid between supervised and unsupervised learning, where the algorithm requires some training data, but a lot less than in the case of supervised learning (possibly an order of magnitude less). Algorithms could be extensions of methods used in either supervised and unsupervised learning — classification, regression, clustering, anomaly detection etc.

* **Reinforcement Learning**
Here the algorithm starts with a limited set of data and learns as it gets more feedback about its predictions over time.