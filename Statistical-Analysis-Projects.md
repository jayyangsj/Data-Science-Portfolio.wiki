flex: 1<Body>
## Project #2: House Price Prediction (in progress)

Data(https://www.kaggle.com/shree1992/housedata):<br/>
<br/>
Challenge of this data:<br/>
lots of missing values and outliers in the response variable and predictor variables. 
Date of measurement, the year the house is built and renovated are not as intuitive to deal with. The missing values and outliers in this data set are cumbersome to deal with. They cannot be simply removed or replaced by column mean. Many criteria must be considered, for example, observation with no bedroom or bathroom but every other feature is within acceptable range(e.g. within 3 standard deviations), we should fix the erroneous entries by filling them with the average of houses that share the same/very similar features and must be within the same neighborhood/location.<br/>
For example, house A is missing the number of bedrooms and bathrooms, but it has reasonable price, lot size and condition in central Seattle. The number of bedrooms and bathrooms should be replaced by the average(or similar) number of bedrooms and bathrooms of the houses that are in the same area and share similar features. Because there's less variation in house price and features within smaller neighborhood, using 'zip code' as a predictor is preferred over 'city'.

1. What is done:<br/>
* replaced missing/erroneous values in price(the response) by the average of the houses in the same location.
* replaced missing/erroneous values in predictor variables by the average of the houses that share the same or similar values in the corresponding features.
* plotted response variable(price) against each of the predictor variables, predictor vs predictor, residual plots against fitted value, QQ plots, detected and removed outliers.
* backward elimination to optimize model; consistently checked summary of fit, anova, R^2, AIC/BIC scores, and VIF each step. Checked multidisciplinary each step, and removed least significant predictor variables.

2. In Progress:<br/>
* Implementing Random Forest Regression & tuning parameters.
* Implementing about artificial neural network(ANN) for Regression.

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
***
<p align="center">
### Presentation
</p>
***
Code:(update coming soon)
<br/>

![](https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Code%201(House%20Price%20Prediction).png)
