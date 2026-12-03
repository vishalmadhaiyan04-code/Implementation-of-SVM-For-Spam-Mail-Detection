# Implementation-of-SVM-For-Spam-Mail-Detection

## AIM:
To write a program to implement the SVM For Spam Mail Detection.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1. Detect File Encoding: Use chardet to determine the dataset's encoding.
2. Load Data: Read the dataset with pandas.read_csv using the detected encoding.
3. Inspect Data: Check dataset structure with .info() and missing values with .isnull().sum().
4. Split Data: Extract text (x) and labels (y) and split into training and test sets using train_test_split.
5. Convert Text to Numerical Data: Use CountVectorizer to transform text into a sparse matrix.
6. Train SVM Model: Fit an SVC model on the training data.
7. Predict Labels: Predict test labels using the trained SVM model.
8. Evaluate Model: Calculate and display accuracy with metrics.accuracy_score.

## Program:
```
/*
Program to implement the SVM For Spam Mail Detection..
Developed by:  VISHAL M
RegisterNumber: 212225240186

import chardet
file='spam.csv'
with open(file, 'rb') as rawdata:
    result = chardet.detect (rawdata.read(100000))
result

import pandas as pd
data=pd.read_csv('spam.csv', encoding='Windows-1252')

data.info()

data.isnull().sum()

x=data["v1"].values
y=data["v2"].values

from sklearn.model_selection import train_test_split
x_train, x_test, y_train,y_test=train_test_split(x,y,test_size=0.2, random_state=0)

from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer()

from sklearn.svm import SVC
svc=SVC()
svc.fit(x_train, y_train)
y_pred=svc.predict(x_test)
y_pred


from sklearn import metrics
accuracy=metrics.accuracy_score(y_test,y_pred)
accuracy
*/
```

## Output:

<img width="708" height="150" alt="image" src="https://github.com/user-attachments/assets/d20deb20-20f7-48a9-98cc-605f4366af69" />

<img width="726" height="237" alt="image" src="https://github.com/user-attachments/assets/5cc09cf0-9934-4cf4-a9d7-0cf55ccca333" />

<img width="414" height="274" alt="image" src="https://github.com/user-attachments/assets/801fa0b7-44ae-4273-98fd-469d30cf1b88" />

<img width="220" height="169" alt="image" src="https://github.com/user-attachments/assets/30b3a459-59e5-4aec-b506-a2ad723cea63" />

<img width="653" height="184" alt="image" src="https://github.com/user-attachments/assets/f2455ccf-5a09-42ff-a0e2-638e6ded8ef1" />

<img width="422" height="131" alt="image" src="https://github.com/user-attachments/assets/9eb24fbb-e15f-4de6-94b1-d89a0eb59f9a" />


## Result:
Thus the program to implement the SVM For Spam Mail Detection is written and verified using python programming.
