# Credit-Card-Fraud-Detection
I have collected a relevant public dataset from kaggle which is a dataset of two day’s credit card transaction in September 2013 by European cardholders.
This dataset presents transactions that occurred in two days, where we have 492 frauds out of 284,807 transactions. The dataset is highly unbalanced, the positive class (frauds) account for 0.172% of all transactions.
Now, loading the csv file to a Pandas DataFrame
<img width="916" height="125" alt="image" src="https://github.com/user-attachments/assets/d009957f-9ed4-4b51-979a-28cc454c17ef" />


Data Analysis and Visualization 
We just try to add the first 5 rows and then last 5 rows of the dataframe.
<img width="975" height="342" alt="image" src="https://github.com/user-attachments/assets/050d195c-cb18-47fc-8df4-f0c42f61663a" />
 



Now we see these different features are present in dataset–
1.	In the first column nothing but it represents time, this is the first transaction and it is the time of first transaction and this time is present in the second.
2.	Now we see these all columns  V1,V2,V3………….V28, these are some features about each vertical transactions, but it can’t gives us a full details about it because we know credit card details are very sensitive  and can’t expose those details for the security reason.These dataset provider convert through Principle analysis method , we convert all the features in numerical values and we go through numerical values for analysis.
3.	In the amount column , basically it is given in US dollars. These are credit card transactions in dollars.
4.	 In the class column is nothing but it represents the transaction is legit or fraud transaction.
            There will be two level-
•	0 -> It represents a legit transaction or normal transaction.
•	1 ->It represents a fraudulent transaction .

We are checking the data informations of credit card
<img width="975" height="306" alt="image" src="https://github.com/user-attachments/assets/916c3db9-8bc0-47bd-858d-b583371bd719" />
 

Now we are checking the missing numbers if any of each column
<img width="975" height="281" alt="image" src="https://github.com/user-attachments/assets/47511b22-3d9c-43aa-8bf9-4ed580018984" />
 
Now we are checking the distribution of legit & fraudulent transactions
<img width="975" height="105" alt="image" src="https://github.com/user-attachments/assets/b232db59-9db2-45d7-b4c5-20423ecea5ee" />
 
Here we are separating the data for details analysis
<img width="975" height="150" alt="image" src="https://github.com/user-attachments/assets/febbeef1-70fd-471c-8f66-19738534ab9d" />
 
Here we are checking the statistical measure of the data
<img width="975" height="345" alt="image" src="https://github.com/user-attachments/assets/fd71f33b-a559-4b17-ae51-c877882804b6" />
 
Now we compare the values of both transactions.
<img width="975" height="181" alt="image" src="https://github.com/user-attachments/assets/244e5984-ca8f-4b55-9d1a-09b8b9834e0e" />
<img width="975" height="136" alt="image" src="https://github.com/user-attachments/assets/1c9590fd-8716-4257-9a04-8805c6337bd1" />
 
 

Data Pre-processing 
As we previously saw, there is so much unbalanced data. Now we have to deal with the unbalanced data by using Under-Sampling Technique.
Here, I am going to build a sample dataset containing similiar distribution of normal transactions and fraudulent transactions. 
As we have seen that there are already 492 fraudulent transactions, So Now we’re going to take random 492 normal transactions and concatenate them with the two dataframes.
<img width="975" height="132" alt="image" src="https://github.com/user-attachments/assets/27950a28-5466-431d-95d6-7e6d5dcc3510" />

 
Here you can also be able to see the legend sample as well as fraudulent sample data points.
<img width="975" height="183" alt="image" src="https://github.com/user-attachments/assets/bbaaa977-7291-417c-b8eb-217ad339484c" />
<img width="975" height="175" alt="image" src="https://github.com/user-attachments/assets/9e222266-35b3-4c8a-a0c0-4015bacc39b6" />

 
 





Also we can be able to see the total value counts of uniformly distributed data.
<img width="975" height="81" alt="image" src="https://github.com/user-attachments/assets/f46ec40d-2a8e-4eab-b559-032db709fa5e" />

 

Now we are able to see mean values of all the columns by using group by. It will help us to check whether we are taking a good or bad sample.
<img width="975" height="125" alt="image" src="https://github.com/user-attachments/assets/d2a47bec-4f60-41d9-b0bb-772aa4032a14" />

 

Now I am going to split the data into features & targets which will help to feed the data in a machine learning model.
<img width="975" height="56" alt="image" src="https://github.com/user-attachments/assets/71c6fcca-540e-443c-996b-c695b21bd6b9" />
 
Now I will print the features & targets separately to understand the data
<img width="975" height="294" alt="image" src="https://github.com/user-attachments/assets/e9865731-db91-4802-bfd3-02d7a33407bd" />
<img width="975" height="211" alt="image" src="https://github.com/user-attachments/assets/6b00e47a-23ef-496c-bd62-ffaaeb152ec0" />

 
 



Now we can split the data into Training Data & Testing Data.Here I am creating 4 variables:- 
i) X_train: All the features of training data will be stored here
ii) Y_train: All the labels of all those corresponding data stored in X_train will be stored here
iii) X_test: 20% of the data will be stored here
iv) Y_test: All the labels of all those corresponding data stored in X_test will be stored here
<img width="975" height="94" alt="image" src="https://github.com/user-attachments/assets/0b819bb2-e94d-4101-b65d-6fd1a5cec0f1" />


 

Model Building 
To train our machine learning model, I am going to use the Logistic Regression model from the sklearn linear model.
<img width="975" height="50" alt="image" src="https://github.com/user-attachments/assets/9db1679e-dca3-4d86-ab48-5e21a93d78ab" />
 
 

Here I am going to train our data using the logistic regression model through which we can predict the accuracy.
<img width="975" height="89" alt="image" src="https://github.com/user-attachments/assets/23e8e5d4-f371-420c-a577-78ef50a34eed" />

 

Results and Conclusion 
Here I am going to evaluate the model based on the accuracy score.
Firstly, I am going to find the accuracy score of the training data
<img width="975" height="132" alt="image" src="https://github.com/user-attachments/assets/cad3ab13-c58f-43e1-b654-37fb1e3046e3" />

 
So, Accuracy score on training  data is around 94%
Secondly, I am going to find the accuracy score of the test data
<img width="975" height="119" alt="image" src="https://github.com/user-attachments/assets/2ff3d910-cab0-44c0-a685-48e3da18a80c" />

 
So, Accuracy score on test data is around 93%
As we can see that accuracy score on training and test data is almost the same, through which we can understand that this model performed well for this data set.



Challenges
The main challenges that I faced are Finding the proper data and finding the best algorithm for the model . Also I faced so many challenges that I learnt through this project.

References 
https://www.kaggle.com/ 
https://scikit-learn.org/
https://numpy.org/
https://pandas.pydata.org/
