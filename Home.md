                                             PYTHON LAB ASSIGNMENT-1
TEAM 7:
member 1 : Chaitanya Sailesh Tondepu
class id : 40
member 2 : Sai Krishna Teja Kunisetty
class id : 17
member 3 : Raziuddin Ahamed
class id : 34

program 1:- Given a list of tuples , dictionary data has to be created from the given user input and the keys , values are to be sorted.
Here sorted(),lambda are used.
program and output:

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/1stprogram.png)

program 2:- Finding the longest substring in a given string with out repeating characters along with the length.

Each character in the string is scanned and if it is present in the list, copy of it is stored.
Extract the substring from starting character upto the scanned character which is found and goes on.
Finally from all the substrings , we take the maximum length substring using max().
Algorithm takes O(n) time.

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/2nd%20program.png)

program 3:-
Airline reservation system program is developed using OOPS concepts of Python.

5 classes Flight, passenger, Employee, Fare, Baggage, Ticket.

Each class members are initialized with a init constructor.

Private variables:

In Employee class e_id is declared as Private.
In Passenger class passport_number is declared as Private.
Inheritance:

Baggage is the parent class, Fare is subclass.

Multiple Inheritance:

Ticket is sub class, Passenger and Fare are parent classes.

Also Multi level inheritance is present here, because Fare class is derived from Baggage class.

code:-

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/3-1code.png)

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/3-2%20code.png)

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/3-3%20code.png)

output:-

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/3rd%20output.png)

4.Apply Multiple regression with EDA on data set and evaluate rmse and r2 scores with applying EDA and before applying EDA
Here we will get less rmse score when EDA is applied and more r2 score .
with out EDA output is shown with commented lines of EDA code.
program:-

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/4-1code.png)

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/4-2%20code.png)

output:-
with EDA 

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/4th%20output%20with%20eda.png)

with out EDA

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/4th%20output.png)

5.we have to apply EDA on data set.
First converting non numerical features to numerical features by importing label encoder
Then finding null values
Later replacing the null values with the mean.
Now, finding best correlated features to the target column for better accuracy.
Now, Data is split into test and training sets and classification techniques are performed to determine ocean proximity of the housing.
Naive bayes, SVM, KNN classifiers are built and accuracy score is calculated.
KNN classifier gives better accuracy.
program:-

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/5-1code.png)

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/5-2%20code.png)

output:-

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/5th%20output.png)

6.We took supermarkets.csv as a dataset 
Loading the dataset and EDA is applied on dataset.
Data is pre-processed and normalized with Standard scalar.
K-means clustering is then applied with k=2 obtained from elbow method.
Silhouette score and elbow method graphs are displayed.

Program:

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/6-1%20code.png)

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/6-2%20code.png)

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/6-3%20code.png)

output:-

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/6-1output.png)

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/6-2%20output.png)

![](https://github.com/chaitanyasailesh/lab-1/blob/master/lab1/documentation/6-3%20output.png)


 





