<h2>What is Logistic Regression ?</h2>

Logistic Regression is a Machine Learning classification algorithm used to predict the probability of a categorical dependent value. The dependent variable is a binary variable that contains the data coded as 1 (success,yes) or 0 (failure,no).

For example, Logistic Regression Models can be used for:

1. Spam filtering (To predict whether an email is a spam)
2. Online Transaction (To determine if a transaction is fraudulent or not)
3. Tumour Malignacy (To predict if a tumour is malignant or not)

An example for a discrete value graph (Tumour Malignacy) is given below:

![Tumour Graph](https://camo.githubusercontent.com/feb6c9a2e4fbdb5f8074fde0668cfcfcef318612/68747470733a2f2f696d6167652e736c696465736861726563646e2e636f6d2f696e74726f64756374696f6e736c756c31726e622d3136303930343038303030372f39352f6d616368696e652d6c6561726e696e672d616e642d646174612d6d696e696e672d31322d3633382e6a70673f63623d31343732393736303539)

Now, classification problems need to not necessarily be binary( Yes or No). It can also be a *multiple classification problem*, which means it could have more than 2 types of classification. For example, there a types on cancer such as Type 2 or Type 3 cancer.

<h2>The Linear Regression Approach : A Naive Approach</h3>

Now, suppose for the graph given above a fit a linear hypothesis, the best fit curve would be somewhat like this (assuming the threshold at 0.5):

![Linear Approach](https://miro.medium.com/max/556/1*mM_qElOkQIZ3eR6nwc9yng.png)

The model basically divides the graph into two halves the value left to the green point can be considered as the negative class and the right as the positive class.

![Threshold](https://miro.medium.com/max/771/1*Kdth3dTZRTeeg0QY3l1P_w.jpeg)

Now an issue would arise if we had an outlier in the data. This would mess up the prediction of the linear model

![Outlier](https://miro.medium.com/max/942/1*57QgHJNelV829yj4XoD8RQ.png)

The green dotted line (Decision Boundary) is dividing malignant tumors from benign tumors but the line should have been at a yellow line which is clearly dividing the positive and negative examples. So just a single outlier is disturbing the whole linear regression predictions. And that is where logistic regression comes into a picture.

<h2>The Logistic Regression Model</h2>

Over here our goal is to find a function that penalizes the curve such that if we encounter an outlier point, it would change the gradient but at the same time maintain and satisfy the previous points. Such functions are called **Activation Functions**.

![Activation Functions](https://camo.githubusercontent.com/ba31a649c3c76d161fe3820a7eb0beb772d3392e/68747470733a2f2f63646e2d696d616765732d312e6d656469756d2e636f6d2f6d61782f313230302f312a5a616644763356556d3630456831304f654a753176772e706e67)

Let's take the example of the sigmoid activation function. Consider *t* as a linear function in a univariate regression model

![eqn1](https://miro.medium.com/max/122/1*k3O9-19tnBEiBm6coaxEpg.png)

So, the logistic equation becomes:

![eqn2](https://miro.medium.com/max/181/1*F4K3_f5UdrJ8OR2iE8sM7w.png)             

Now when we encounter an outlier, the model takes care of it

![Outlier Handled](https://miro.medium.com/max/602/1*EVzm1iP8tx0Opvw-ph-XrA.png)   

<h2>Decision Boundary and Hypothesis Prediction</h2>

In logistic regression we deal with probabilities and hence the output of the model's prediction depends on this probability as our hypothesis function provides a probabilistic answer. In such cases, we would have to provide a threshold value that segregates the classes we have the dataset (such as the yes and no).

Such a prediction based on the threshold value results in a curve that provides a boundary between the classes, termed as the **Decision Boundary**.

*Note: The decision boundary is not dependent on the training set but instead on the hypothesis function*

**Binary (Simple) Variate Logistic Regression** has a **Linear decision boundary**

![Linear Boundary](https://miro.medium.com/max/324/1*7o1wYWUViSo_BDTbxezZhg.jpeg)

![Linear Equation](https://miro.medium.com/max/362/1*i3YkEz2QHfhfD6fwZJUsig.png)

**Multi-Variate Logistic Regression** has a **Non-Linear decision boundary**

![Non-Linear Boundary](https://miro.medium.com/max/408/1*dZ-9rn0vG7fZacc33k8Zwg.jpeg)

![Non-Linear Equation](https://miro.medium.com/max/332/1*WrjkswcLc0oqxIN5rNT2dg.png)

<h2>External Material</h2>

1. https://www.youtube.com/watch?v=-la3q9d7AKQ
2. https://www.youtube.com/watch?v=t1IT5hZfS48
3. https://www.youtube.com/watch?v=F_VG4LNjZZw
4. https://www.youtube.com/watch?v=HIQlmHxI6-0
