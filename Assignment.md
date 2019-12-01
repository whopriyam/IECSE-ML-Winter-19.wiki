# Assignments Week 1
# Assignment 1 - Basic Python
## Important
Before you turn this problem in, make sure everything runs as expected. First, **restart the kernel** (in the menubar, select Kernel -> Restart) and then **run all cells** (in the menubar, select Cell -> Run All).

Make sure you fill in any place that says `YOUR CODE HERE` or "YOUR ANSWER HERE"

**Note:** For the questions given below, we have given you along with it examples of each question, and also the basic template of the function. we have also provided the test cases that need to be passed in the form of assert statements. 
You can look up assert statements in python online.
If your assert statements don't give any error that means your code works fine and has satisfied the test cases. 
You just need to copy paste the assert functions at the end of your code to check if your program function works. It is applicable for both native python installations as well as jupyter-notebooks.

<br>

**Note:** You guys may may search online for certain functions, but we want you guys to try your best while attempting these assignments as they are fundamental in improving your grasp over Python. You can always discuss solutions with your friends, but copying your friend's code is discouraged. Rather we encourage you to ask doubts on the group or else approach your mentors for any difficulties.

## 1 
Find the last element of a list. <br>
Eg., l = [1, 2, 3, 4] <br>
last_element(l) -> 4


```python
def last_element(l):
    """
    Returns last element of list l
    """
    # YOUR CODE HERE
    
```

Your function should return 4. Check that it does


```python
last_element([1, 2, 3, 4])
```




    4




```python
"""Testing code for last_element"""
assert last_element([1]) == 1
assert last_element(["Hello", "World"]) == "World"

```

## 2 
Find the number of elements in a list.<br> 
Eg., l = [1, 2, 3, 4] <br>
num_elements(l) -> 4


```python
def num_elements(l):
    """
    Returns number of elements in the list l
    """
    # YOUR CODE HERE    
```


```python
"""Testing code for num_elements"""
assert num_elements([2, 3, 4])==3

```

## 3 
Reverse a list and return it. <br>
Eg., l = [1, 2, 3, 4] <br>
reverse_list(l) -> [4, 3, 2, 1]


```python
def reverse_list(l):
    """
    Returns the reverse of a list l
    """
    # YOUR CODE HERE
```


```python
"""Testing code for reverse_list"""
assert reverse_list([2, 3, 4])== [4, 3, 2]

```

## 4 
Find whether a list a palindrome -> a sequence that reads the same forwards and backwards <br>
is_palindrome([1, 2, 1]) -> True <br>
is_palindrome([1, 2, 3, 2, 1] -> True <br>
is_palindrome([1, 2, 3, 1]) -> False


```python
def is_palindrome(l):
    """
    Returns True if l is a palindrome, False otherwise
    """
    # YOUR CODE HERE
    

```


```python
"""Testing code for is_palindrome"""

assert(is_palindrome([1, 2, 1])) == True
assert(is_palindrome([1, 2, 3, 2, 1])) == True
assert(is_palindrome([1, 2, 3, 4])) == False

```

### 5
Replace consecutive duplicate elements of list with single element. <br>
Eg., l = [a, a, a, b, b, c, a, a, d, d, d, x, x] <br>
compress(l) -> [a, b, c, a, d, x]


```python
def compress(l):
    """
    Returns a list with consecutive duplicate elements replaced by a single element
    """
    # YOUR CODE HERE
      
      
    
    
```


```python
"""Testing code for compress"""

assert(compress([1, 2, 2])) == [1, 2]
assert(compress([1, 2, 2, 2, 1, 1, 3, 'x', 'x', 'x'])) == [1, 2, 1, 3, 'x']

```

## 6 
Pack consecutive duplicates of list elements into sublists. <br>
Eg., l = [1, 1, 1, 2, 2, 3, 3, 4]
pack(l) -> [ [1,1,1], [2,2], [3,3], [4] ]


```python
def pack(l):
    """
    Returns a list with consecutive duplicate elements packed into sublists
    """
    # YOUR CODE HERE
```


```python
"""Testing code for pack"""
assert(pack([1, 1, 1, 2]) == [[1, 1, 1], [2]])
assert(pack([1, 1, 1, 2, 1, 1, 3, 3, 3])) == [[1, 1, 1], [2], [1, 1], [3, 3, 3]]
```

## 7 
Given two indices, i and k, the slice is the list containing the elements between the i'th and k'th element of the original list (left limit included). Start counting the elements with 0.

Eg., l = [1, 3, 9, 8, 7];
slice(l, 1, 3) --> [3, 9]



```python
def slice(l, i, k):
    """
    Returns a list containing the elements between i'th and k'th elements of original list l.
    """  
    # YOUR CODE HERE
     
```


```python
"""Testing code for slice"""
assert(slice([1, 3, 8, 9, 7], 1, 3)) == [3,8]
assert(slice([1, 4, 6, 'x', 9, 0], 2, 10)) == [6, 'x', 9, 0]

```

## 8
Given a list l, index i and element elem, return a new list with elem at index i <br>
Eg., l = [1, 3, 9, 8, 7]; <br>
insert_element(l, 1, 3) --> [1, 3, 9, 1, 8, 7]


```python
def insert_element(l, i, elem):
    """
    Returns a new list containing elem at index i. If i > len (l), insert element at the end of the list
    """      
    # YOUR CODE HERE
        
      
    
```


```python
"""Testing code for insert_element"""
assert(insert_element([1, 2, 3, 4,], 2, 5)[2]) == 5
assert(insert_element([1, 5, ], 3, 5)) == [1, 5, 5]

```


# Assignment 2
Plot the data given the dataset, the link to which you shall fine [here](https://github.com/whopriyam/IECSE-ML-Winter-19/blob/master/Sample1.csv). Your plot should look something like [this](https://github.com/whopriyam/IECSE-ML-Winter-19/blob/master/Plot1.png). 
# Assignment 3
Week 1 of the course **Machine Learning by Andrew Ng on Coursera**, including all the quizzes. You will find the link to the course [here](https://www.coursera.org/learn/machine-learning).

# Disclaimer
Solutions to assignment questions should be uploaded on the repo on your own branch. **Do not push them to master.**

# Reference:
1. https://medium.com/@ageitgey/machine-learning-is-fun-80ea3ec3c471
2. https://medium.com/deep-math-machine-learning-ai/different-types-of-machine-learning-and-their-types-34760b9128a2