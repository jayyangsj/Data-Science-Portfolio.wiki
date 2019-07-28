## Project #2: House Price Prediction (in progress)

Data(https://www.kaggle.com/shilpitha/house-price-prediction): 4600 observations and 15 features.<br/>
<br/>
Challenge of this data: lots of missing values and outliers in the response variable, and outliers in predictor variables. 
Can not simply replace missing values by the mean of the price column. Date of measurement, the year the house is built and renovated are not as intuitive to deal with.<br/>

1. What is done:<br/>
* replaced missing values and erroneous values by the average according to the corresponding location of that observation.
* plotted response variable(price) against each of the predictor variables, residual plots against fitted value, detected and removed outliers, checked multidisciplinary and removed least significant predictor variables.
* backward elimination to optimize model; consistently checked summary of fit, anova, R^2, AIC/BIC scores, and VIF each step.

2. In Progress:<br/>
* Implementing Random Forest Regression & tuning parameters.
* Learning about artificial neural network(ANN) for Regression.

packages used in R: caTools, car, ggplot2, randomForest, etc<br/>
<br/>
<br/>
***
Sample pairwise plots: response against each of the predictors from a total of 14 plots(coming soon).<br/>
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot2.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot3.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot4.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot5.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot6.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot7.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot8.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot9.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot10.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot11.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot12.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot13.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot14.png" width="200">
<img src="https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Rplot15.png" width="200">
<br/>
Partial Code:
<br/>

![](https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Code%201(House%20Price%20Prediction).png)
