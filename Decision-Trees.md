# Decision Trees

***
Till now we have covered briefly an Introduction to Python and Machine Learning, Linear and Logistic Regression. In this section, we'll look at another algorithm, which is simple to understand and yet very useful- **Decision Trees**.

## What are Decision Trees? 
A **decision tree** is a decision support tool that uses a tree-like graph or model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm that only contains conditional control statements. 

Sounds a bit complicated, isn't it?

Let's break it down.

Decision tree builds classification or regression models in the form of a **tree structure**. It breaks down a data set into smaller and smaller subsets while at the same time an associated decision tree is incrementally developed. The final result is a tree with decision nodes and leaf nodes. A decision node has two or more branches. Leaf node represents a classification or decision. The topmost decision node in a tree which corresponds to the best predictor called root node. Decision trees can handle both categorical and numerical data.
![](https://i.imgur.com/VyVqBGe.png)

The basic idea is that, any form of prediction(Classification or Regression) can be made by asking a set of simple questions, with simple answers, and each answer gives us a smaller set of possibilities for the next question.

Imagine going to a doctor with a chest congestion. Chest congestion can be a symptom of a large number of diseases. The first question that the doctor asks, is if you are a smoker or not. Depending upon the answer, it rules out a number of possibilities. Then the following relevant questions can be- the type of cough(wet or dry), frequency of coughing, and other relevant information. With each question, the number of possibilites reduce, and eventually the doctor is able to narrow down to one disease, and makes a prediction. This is how a decision tree works. 

Now that we got the intuition, let's look at some terminologies used in decision trees, before moving on to the properties of it.

## Important Terminology related to Decision Trees
***
![](https://i.imgur.com/0POPbfp.png)
1. **Root Node:** It represents entire population or sample and this further gets divided into two or more homogeneous sets.
2. **Splitting:** It is a process of dividing a node into two or more sub-nodes. 
3. **Decision Node:** When a sub-node splits into further sub-nodes, then it is called decision node.
4. **Leaf/ Terminal Node:** Nodes with no children (no further split) is called Leaf or Terminal node.
5. **Pruning:** When we reduce the size of decision trees by removing nodes (opposite of Splitting), the process is called pruning.
6. **Branch / Sub-Tree:** A sub section of decision tree is called branch or sub-tree.
7. **Parent and Child Node:** A node, which is divided into sub-nodes is called parent node of sub-nodes where as sub-nodes are the child of parent node.
8. **Depth of a Tree:** The longest path between the root node and a leaf node. 

There are couple of algorithms there to build a decision tree , a few which are
*  **CART (Classification and Regression Trees)** → uses Gini Index(Classification) as metric.
* **ID3 (Iterative Dichotomiser 3)** → uses Entropy function and Information gain as metrics.

So the main question arises. Which question to ask first, or in other words, which attribute should be used at the root node, to split the dataset?

**Answer:** determine the attribute that best classifies the training data; use this attribute at the root of the tree. Repeat this process at for each branch.

### Advantages of Decision Trees
1. Easy to Understand: Unlike other ML algorithms, which work like a black-box, Decision Trees mimic human decision-making, and are easier to interpret.
2. It can almost fit any kind of data, and non linear relationships between features, does not affect the performance of the tree.
3. It can handle both numeric and categorical data.
4. It requires no data preprocessing.

### Disadvantages of Decision Trees
1. Prone to Overfitting: Decision-tree learners can create over-complex trees that do not generalize the data well. This is called overfitting. Trees with greater height, tend to overfit more, and end up even segregating the outlier points or noisy data.
2. High Variance: Decision trees have a high variance. Decision trees can be unstable because small variations in the data might result in a completely different tree being generated.
3. Decision Tree algorithms are **greedy** by nature, and greedy algorithms do not always guarantee to converge to a global optima.

![](https://i.imgur.com/WlGmcLi.jpg)

### Methods to avoid overfitting:
1. Controlling Tree Size: Since trees with bigger size, and greater complexity tend to overfit, we try to control the size, by either reducing the height, specifying the max number of splits to be made,etc.
2. Tree Pruning: Another method is to remove decision nodes, which are irrelevant, and are not contributing to the correct classification of the model.

## Creating Decision Trees with Sci-kit Learn
Unlike Linear and Logistic Regression, we will not be implementing Decision trees from scratch. We will be using Sci-kit learn library in Python, which provides an in-built function for Decision Trees.

An example implementation can be found [here](https://github.com/whopriyam/IECSE-ML-Winter-19/blob/master/Week%204/CarBrandClassification.ipynb).

### Further Learning
We have covered briefly, the concept behind Decision Trees, and have provided an implementation to help you. However, we strongly recommend you to study these topics in depth, before applying them on your own. 

For more information, refer the following articles:

[In-depth guide to Decision trees](https://medium.com/greyatom/decision-trees-a-simple-way-to-visualize-a-decision-dc506a403aeb)

[Decision Trees in ML](https://towardsdatascience.com/decision-trees-in-machine-learning-641b9c4e8052)

[Decision Trees](https://medium.com/@rishabhjain_22692/decision-trees-it-begins-here-93ff54ef134)

[Decision Tree Algorithms](https://medium.com/deep-math-machine-learning-ai/chapter-4-decision-trees-algorithms-b93975f7a1f1)


 





