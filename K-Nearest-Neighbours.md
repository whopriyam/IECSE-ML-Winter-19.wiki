**K-nearest neighbors (KNN)** algorithm is a type of supervised ML algorithm which can be used for both classification as well as regression predictive problems. However, it is mainly used for classification predictive problems in industry. The following two properties would define KNN well:

**Lazy learning algorithm** − KNN is a lazy learning algorithm because it does not have a specialized training phase and uses all the data for training while classification.

**Non-parametric learning algorithm** − KNN is also a non-parametric learning algorithm because it doesn’t assume anything about the underlying data.

## How does the KNN algorithm work?
Let’s take a simple case to understand this algorithm. Following is a spread of red circles (RC) and green squares (GS) :

![github-help](https://user-images.githubusercontent.com/43319565/71444412-0774c880-2737-11ea-9ee2-dad825694bfb.png)

You intend to find out the class of the blue star (BS) . BS can either be RC or GS and nothing else. The “K” is KNN algorithm is the nearest neighbors we wish to take vote from. Let’s say K = 3. Hence, we will now make a circle with BS as center just as big as to enclose only three datapoints on the plane. Refer to following diagram for more details:

![github-help](https://user-images.githubusercontent.com/43319565/71444411-06dc3200-2737-11ea-8503-aa24cf92ecaf.png)

The three closest points to BS is all RC. Hence, with good confidence level we can say that the BS should belong to the class RC. Here, the choice became very obvious as all three votes from the closest neighbor went to RC. The choice of the parameter K is very crucial in this algorithm. Next we will understand what are the factors to be considered to conclude the best K.
 
## How do we choose the factor K?
First let us try to understand what exactly does K influence in the algorithm. If we see the last example, given that all the 6 training observation remain constant, with a given K value we can make boundaries of each class. These boundaries will segregate RC from GS. The same way, let’s try to see the effect of value “K” on the class boundaries. Following are the different boundaries separating the two classes with different values of K.

![github-help](https://user-images.githubusercontent.com/43319565/71444410-06dc3200-2737-11ea-813f-1b36567d05fb.png)

![githib-help](https://user-images.githubusercontent.com/43319565/71444409-06dc3200-2737-11ea-8bc1-b6c3a945db32.png)


If you watch carefully, you can see that the boundary becomes smoother with increasing value of K. With K increasing to infinity it finally becomes all blue or all red depending on the total majority.  The training error rate and the validation error rate are two parameters we need to access on different K-value. Following is the curve for the training error rate with varying value of K :

![github-help](https://user-images.githubusercontent.com/43319565/71444408-06439b80-2737-11ea-9951-d0038823528a.png)

As you can see, the error rate at K=1 is always zero for the training sample. This is because the closest point to any training data point is itself.Hence the prediction is always accurate with K=1. If validation error curve would have been similar, our choice of K would have been 1. Following is the validation error curve with varying value of K:

![github-help](https://user-images.githubusercontent.com/43319565/71444407-06439b80-2737-11ea-8002-184610eb2a63.png)

This makes the story more clear. At K=1, we were overfitting the boundaries. Hence, error rate initially decreases and reaches a minima. After the minima point, it then increase with increasing K. To get the optimal value of K, you can segregate the training and validation from the initial dataset. Now plot the validation error curve to get the optimal value of K. This value of K should be used for all predictions.

We can implement a KNN model by following the below steps:
Load the data
Initialise the value of k
1. For getting the predicted class, iterate from 1 to total number of training data points-
Calculate the distance between test data and each row of training data. Here we will use Euclidean distance as our distance metric since it’s the most popular method. The other metrics that can be used are Chebyshev, cosine, etc.
2. Sort the calculated distances in ascending order based on distance values
3. Get top k rows from the sorted array
4. Get the most frequent class of these rows
5. Return the predicted class


You can find the implementation [here](https://github.com/whopriyam/IECSE-ML-Winter-19/blob/master/Week%204/Knn_sklearn.ipynb)




## References:
https://www.geeksforgeeks.org/k-nearest-neighbours/

https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html

https://www.youtube.com/watch?v=UqYde-LULfs