## Project #2: House Price Prediction (in progress)

Data(https://www.kaggle.com/shilpitha/house-price-prediction): 4600 observations and 15 features.<br/>
What is done:<br/>
Data Pre-processed:
replaced missing values and erroneous values by the average of the column, plotted response variable(price) against all predictor variables, residual plots, detected and removed outliers, checked multidisciplinary and removed least significant predictor variables.
<br/>
Fitting the model: 
built a multiple linear regression model, optimizing it using backward elimination, forward selection, forward/backward selection, analyzed the summary of fit, and checked ANOVA.
Evaluated model using AIC, BIC, R^2 and adjust R^2.

In Progress: 
Implementing Random Forest Regression and ANN for Regression & optimizing model.

packages used in R: caTools, car, ggplot2<br/>
<br/>
<br/>
## 
Sample pairwise plots: response against each of the predictors from a total of 14 plots.<br/>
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
