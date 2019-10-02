Data(Kaggle.com): There are 30 predictor variables and 1 binary response variable. The binary outcome is benign or malignant. The data is already cleaned. This is an exercise to learn about classification using ANN, Random Forest and kernal SVM. <br/>

#### ANN:<br/>
The Artificial Neural Networks model was built with 30 variables in the input layer, 16 neutrons in each of the two columns in the hidden layer, and one binary output layer to predict breast cancer condition. The stochastic gradient descent mini batch size was 10 and the number of epochs was 100.<br/>
The result is amazingly accurate. </br>
![](https://github.com/jayyangsj/Storage/blob/master/ANN%20outcome.png)<br/>
The confusion matrix shows there's one misclassification. <br/>
<img src="https://github.com/jayyangsj/Storage/blob/master/ANN%20result%201.png" width="400"><br/>
<img src="https://github.com/jayyangsj/Storage/blob/master/ANN%20result%202.png" width="400"><br/>
<br/>
Predicted results vs test set values<br/>
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/y_test%20vs%20y_pred_1.png" width="140">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/y_test%20vs%20y_pred_2.png" width="140">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/y_test%20vs%20y_pred_3.png" width="140">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/y_test%20vs%20y_pred_4.png" width="140">
<br/>

#### Random Forest: <br/>
The result is very good. The confusion matrix shows no misclassification.<br/>
![](https://github.com/jayyangsj/Storage/blob/master/RF%20outcome.png)
<br/>

#### Kernal SVM: <br/>
Kernal SVM is used for classification and it also performed amazingly well. <br/>
![](https://github.com/jayyangsj/Storage/blob/master/Kernal%20SVM%20outcome.png)<br/>

Extremely high accuracy is due to the nature of breast cancer data. Almost all classification models perform really well with this type of data. <br/>

#### Naive Bayes: <br/>
![](https://github.com/jayyangsj/Storage/blob/master/NB%20outcome.png)<br/>

#### logistic Regression: <br/>
![](https://github.com/jayyangsj/Storage/blob/master/LR%20outcome.png)<br/>


### Code:<br/>
`import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.model_selection import train_test_split
df = pd.read_csv('data.csv')
df.head(5)
X = df.iloc[:, 1:31].values
from sklearn.preprocessing import LabelEncoder, OneHotEncoder
label = LabelEncoder()
X[:, 0] = label.fit_transform(X[:, 0])
hotPotato = OneHotEncoder(categorical_features = [0])
X = hotPotato.fit_transform(X).toarray()
X = X[:, 1:]
y = X[:, 0]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)
from sklearn.metrics import confusion_matrix
from sklearn.svm import SVC
classifierSVM = SVC(kernel = 'rbf', random_state = 0)
classifierSVM.fit(X_train, y_train)
y_predSVM = classifierSVM.predict(X_test)
y_predSVM - y_test
cmSVM = confusion_matrix(y_test, y_predSVM)
cmSVM
accuraciesSVM = cross_val_score(estimator = classifierSVM, X = X_train, y = y_train, cv = 10)
accuraciesSVM.mean()
accuraciesSVM.std()

from sklearn.ensemble import RandomForestClassifier
classifierRF = RandomForestClassifier(n_estimators = 10, criterion = 'entropy', random_state = 0)
classifierRF.fit(X_train, y_train)
y_predRF = classifierRF.predict(X_test)
cmRF = confusion_matrix(y_test, y_predRF)
cmRF
accuraciesRF = cross_val_score(estimator = classifierRF, X = X_train, y = y_train, cv = 10)
accuraciesRF.mean()
accuraciesRF.std()

from sklearn.naive_bayes import GaussianNB
classifierNB = GaussianNB()
classifierNB.fit(X_train, y_train)
y_predNB = classifierNB.predict(X_test)
cmNB = confusion_matrix(y_test, y_predNB)
cmNB

from sklearn.linear_model import LogisticRegression
classifierLR = LogisticRegression(random_state = 0)
classifierLR.fit(X_train, y_train)
y_predLR = classifierLR.predict(X_test)
cmLR = confusion_matrix(y_test, y_predLR)
cmLR

import keras
from keras.models import Sequential
from keras.layers import Dense
classifierANN = Sequential()
classifierANN.add(Dense(output_dim = 12, init = 'uniform', activation = 'relu', input_dim = 30))
classifierANN.add(Dense(output_dim = 12, init = 'uniform', activation = 'relu'))
classifierANN.add(Dense(output_dim = 1, init = 'uniform', activation = 'sigmoid'))
classifierANN.compile(optimizer = 'adam', loss = 'binary_crossentropy', metrics = ['accuracy'])
classifierANN.fit(X_train, y_train, batch_size = 10, nb_epoch = 100)
y_predANN = classifierANN.predict(X_test)
y_predANN = (y_predANN > 0.5)
cmANN = confusion_matrix(y_test, y_predANN)
cmANN
`
