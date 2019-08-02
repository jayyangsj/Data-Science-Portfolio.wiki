## Project #2: House Price Prediction 
> (in progress, incomplete, rough draft)<br/>

Data source: https://www.kaggle.com/shree1992/housedata <br/>
<br/>
Challenge of this data:<br/>
lots of missing values, erroneous values, outliers in the response variable and (influential)predictor variables. 
Date of measurement, the year the house is built and renovated are not as intuitive to deal with. The erroneous values and outliers in this data set are cumbersome to deal with. They cannot be simply replaced by column mean unless there are very few of those observations in proportion to the observations in the data set.<br/>
Many areas in real estate prices must be considered. For example, observation with no bedroom or bathroom but every other feature is within acceptable range(e.g. within 3 standard deviations), we should fix the erroneous entries by filling them by the average of houses that share the same/very similar features and must be within the same neighborhood/location.<br/>
For example, house A is missing the number of bedrooms and bathrooms, but it has reasonable price, lot size and condition in central Seattle. The number of bedrooms and bathrooms should be replaced by the average(or similar) number of bedrooms and bathrooms of the houses that are in the same area and share similar features. Because there's less variation in house price and features within smaller neighborhood, using 'zip code' as a predictor is preferred over 'city'.

1. What is done:<br/>
* replaced missing/erroneous values in price(the response) by the average of the houses in the same location and have similar features.
* replaced missing/erroneous values in predictor variables by the average of the houses that share the same or similar values in the corresponding features.
* plotted response variable(price) against each of the predictor variables, predictor vs predictor, residual plots against fitted value, QQ plots, detected and removed outliers.
* backward elimination to optimize model; consistently checking summary of fit, anova, R^2, AIC/BIC scores, and VIF each step. Dealt with multidisciplinary by removing the least significant predictor variable among the heavily correlated predictors until vif score is acceptable(e.g. below 3 or 5).<br/>

Implemented Random Forest Regression and found optimal number of trees. Working on learning about and implementing other techniques that are used in random forest regression.

2. In Progress:<br/>
* Converting manual code to R functions or for loops that find outliers, influential values, plotting all pairwise plots, and missing values, etc.
* Polishing work already done
* Learning more about random forest regression.

packages used in R: caTools, car, ggplot2, randomForest, MASS, etc.<br/>
<br/>
<br/>
***
<p align="center">
Presentation
</p>
<br/>
Introduction:
The data has the following features:
bedrooms,bathrooms,sqft_living,sqft_lot,floors,waterfront,view,condition,sqft_above,sqft_basement,yr_built,yr_renovated,street,city,statezip,country.<br/>
Features country, city, and street are removed. All houses are in Washington state and statezip is more specific than city, and street is unique for each observation.<br/>
Two feature names are changed slightly for ease of plotting and reading.<br/>
Three features are related to time. Date is encoded as categorical since there aren't many different dates and it is not a cohort analysis; year_built(yr_built) and year_renovated(yr_renovated) are replaced by the number of years elapsed until this year(2019). Year_renovated might be changed to binary or ordinal in about 3 to 4 categories. These two time-related features might be handled differently later on in this project. <br/>
<br/>

> #### Data prepressing:<br/>
visualized data outliers, influential and leverage points, examine patterns, checking correlation between predictors, etc.<br/>
moving response column to the first column of the dataframe<br/>


converting price to (price/1000)K for better plots and seeing less numbers(optional)<br/>


checking for missing values.<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Checking%20missing%20values.png)<br/>

price against each predictor plots:<br/>
https://github.com/jayyangsj/Storage/blob/master/price%20vs%20predictor%20w%20outlier.pdf
<br/>
From price vs sqft_living plot, we can see a linear relationship. However, there are extreme observations are obscuring the plot. If fitted with these observation, the model can be very inaccurate. There are also possible influential points that would significantly decrease the accuracy of the model as well. <br/>
pairwise predictor only plots:<br/>
https://github.com/jayyangsj/Storage/blob/master/predictor%20vs%20predictor%20w%20outlier.pdf
<br/>
correlation matrix<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Correlation%20Matrix.png)
<br/>

Visualized data before handling possible influential, leverage or outliers to have a general idea of the data. Learned more knowledge about real estate and relevant data. For example, sqft_above is defined as sqft_living(size of living space) minus sqft_basement(size of basement), therefore, sqft_living should have higher correlation to sqft_above.<br/>



Studied data and fixed observations that have missing or erroneous values<br/>
The extreme cases spotted in plots are checked. They are not erroneous entries, so they are removed.<br/>
On to next, screen out outliers(unusual obs. in response), influential points and leverage points(unusual obs. in predictors).

There are houses that do not have a price(free house? don't think so!). We must fix that.<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Obs%20missing%20price.png)<br/>
The value is replaced by the average of each state the house is in.　The ideal way is to compare significant predictors and take the average of those observations that share similarities in their features. <br/>
![](https://github.com/jayyangsj/Storage/blob/master/Obs%20missing%20price(code).png)<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Obs%20missing%20price(fixed).png)<br/>

Spotted another error. Checked price average and trend for the city and zip code to confirm error. Unfortunately, there's no data for the price of houses in 1992 on Zillow. Since we assume the data set mostly correct while it was collected and recorded. All houses with extremely low prices are also checked. <br/>
![](https://github.com/jayyangsj/Storage/blob/master/Another%20error%20price%20(7800).png)<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Price%20check%20on%20Zillow%20(Algona%20WA%2098001).png)<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Zillow%20house%20price%20trend%20(Algona%20WA%2098001).png)<br/>

<br/>
Two observations are missing entries for bedroom & bathroom. They are fixed by using the average of the houses that are in the same area and share the same price range.<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Obs%20missing%20bed.png)<br/>
<br/>


re-plotting(repeat 3)

<br/>
Model building: Multi linear regression
Model optimization and validation<br/>
> sqrt(sum((y_pred - test_set$price))^2 / nrow(test_set))
[1] 438.772
***
<br/>

Alternative method: random forest regression<br/>
![](https://github.com/jayyangsj/Storage/blob/master/random%20forest%20plot.png)<br/>
![](https://github.com/jayyangsj/Storage/blob/master/random%20forest(code).png)<br/>
Random forest has the least error when there are 94 decision trees.<br/>
> sqrt(forest$mse[which.min(forest$mse)])<br/>
[1] 225.7807<br/>
> forest_pred = predict(forest, newdata = test_set2)<br/>
> sqrt(sum((forest_pred - test_set2$price)^2) / nrow(test_set2))<br/>
[1] 169.558<br/>
<br/>
Conclusion:<br/>
The difference in RMSE is large. 169.558(rf) vs 438.772(mlr). Random forest is much easier to implement in R and produces much more accurate predictions. 

Code:(update coming soon)
<br/>

![](https://github.com/jayyangsj/Data-Science-Portfolio/blob/master/Code%201(House%20Price%20Prediction).png)

***

***

***
````