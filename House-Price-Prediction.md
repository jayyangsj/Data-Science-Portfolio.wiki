> (in progress, incomplete, rough draft)<br/>

Data source: https://www.kaggle.com/shree1992/housedata <br/>
<br/>
##### Challenge of this data:<br/>
The biggest challenge of this project is cleaning it. <br/>
There are a lot of erroneous values, outliers in the response and influential predictor variables. Quite a few times, some observations managed to stay hidden from detection. In order to pre-process data as ideal as possible, this step has been cumbersome.<br/>
0 price houses could not be simply replaced by column mean unless there are very few of those observations in proportion to the number of observations in the data set.<br/>
Many areas in real estate prices were considered. For example, observation with no bedroom or bathroom but every other feature is within an acceptable range(e.g. within 3 standard deviations), the erroneous entries are filled by the average of houses that share the same or similar features and are within the same neighborhood/location(used state zip code).<br/>
For example, house A is missing the number of bedrooms and bathrooms, but it has a reasonable price, lot size, and condition in central Seattle. The number of bedrooms and bathrooms was replaced by the average number of bedrooms and bathrooms of the houses that are in the same area and within a certain range of features(e.g. lot size). However, it may not be necessary to consider too many features. Price of houses have extreme variations depending on the location, so it might suffice to use the average of prices according to house location. <br/>

1. What is done:<br/>
* replaced erroneous values in price(the response) by the average of the houses in the same location and have similar feature values.
* replaced erroneous values in predictor variables by the average of the houses that share the same or similar values in the corresponding features.
* plotted response variable against each of the predictor variables, predictor vs predictor, residual plots against fitted value, QQ plots, detected and removed outliers.
* backward elimination to optimize model; consistently checking summary of fit, anova, R^2, AIC/BIC scores, and VIF each step. Dealt with multidisciplinary by removing the least significant predictor variable among the heavily correlated predictors until vif score is acceptable(e.g. below 3 or 5).<br/>
* Implemented Random Forest Regression and found optimal number of trees. Working on implementing additional techniques that are used in random forest regression.<br/>

2. In Progress:<br/>
* Optimizing code and converting some code to functions.
* Uploading more graphics and code; polishing work already done.
* Learning more about the application and practicality about the random forest by reading scholarly papers and learning online.<br/>

packages used in R: caTools, car, ggplot2, randomForest, MASS, etc.<br/>
<br/>
<br/>

***
<p align="center">
**Presentation**
</p>
<br/>

> #### Introduction:<br/>
(coming soon)<br/>
> #### Data prepressing:<br/>
Country, city, and street Features were removed. All houses are in Washington state. Street is unique for each observation. 
We could use either city or state zip code as a categorical feature for location.<br/>
Two feature names were changed from yr_built & yr_renovated to year_built & year_renovated for aesthetics in plots. Three features are related to time: date is encoded as categorical since there aren't many different dates and it is not a cohort analysis. Year_built and year_renovated are replaced by the number of years elapsed until the current year(2019). Year_renovated might be changed to binary or ordinal in about 3 to 4 categories using the decision tree. These two time-related features might be handled differently later. <br/>
moved response column to the first column of the data frame.<br/>
converted price to (price/1000)K for better plots and seeing less 0's. (optional)<br/>

checked for missing values.<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Checking%20missing%20values.png)
<br/>
visualized data to find outliers, influential and leverage points, examine patterns and check correlation among predictors, etc. I personally prefer seeing a lot of plots, from basic pairwise plots to large scatter plots with analytics.<br/>
price against each predictor plots:<br/>
https://github.com/jayyangsj/Storage/blob/master/price%20vs%20predictor%20w%20outlier.pdf
<br/>
We can see some linear relationship between response and a few predictors. For example, price vs sqft_living plot, and it makes sense intuitively. However, there are extreme observations that ruined the plots. The model would be extremely inaccurate and most further visualization can be unreadable. <br/>
There are also possible influential points that would significantly decrease the accuracy of the model as well. Those will be kept for now and dealt with later on. <br/>

pairwise predictor only plots:<br/>
https://github.com/jayyangsj/Storage/blob/master/predictor%20vs%20predictor%20w%20outlier.pdf
<br/>
correlation heatmap<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Correlation%20Heatmap.png)
<br/>
A large scatter plot of all features with analytics is stored as a pdf file for better view.<br/> 
https://github.com/jayyangsj/Storage/blob/master/massive%20scatter%20plot.pdf<br/>
Learned more knowledge about real estate and relevant data. For example, sqft_above is defined as sqft_living(size of living space) minus sqft_basement(size of basement), therefore, sqft_living should have higher correlation to sqft_above. It is deemed to remove two of these predictors before we fit the model, but a model is fitted with all observations and all 15 predictors just to see how bad it is.<br/>
======================================================insert img

Taking care of erroneous values: <br/>
Studied data and fixed observations that have erroneous values.<br/>
The 3 extreme cases spotted in plots are checked. 2 of which are erroneous entries and removed. One other entry is a luxurious house and removed since the interest is not determining the average of luxurious houses. (It is, however, controversial to remove points without determining if they really have no value to the study or the model). Moreover, these points will obscure most plots later on.<br/>

Fixed erroneous or missing values(0 price) in response. The data didn't have any NA entries so missing values were not detected in earlier step. So 0 price, 0 bedrooms and 0 bathrooms are treated as missing values and replaced. <br/>
![](https://github.com/jayyangsj/Storage/blob/master/Obs%20missing%20price.png)<br/>
The values was replaced by the average price the houses that have the same zip code. (implementing: also consider similar values in other features).<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Obs%20missing%20price(code).png)<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Obs%20missing%20price(fixed).png)<br/>

Non zero erroneous value in response. Checked price average and trend in the corresponding city, zip code and other features for confirmation. Unfortunately, there's no data for the price of houses in 1992 on Zillow. An official record can be very helpful to validate the data. All houses with extremely low prices are also checked. <br/>
![](https://github.com/jayyangsj/Storage/blob/master/Another%20error%20price%20(7800).png)<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Price%20check%20on%20Zillow%20(Algona%20WA%2098001).png)<br/>
![](https://github.com/jayyangsj/Storage/blob/master/Zillow%20house%20price%20trend%20(Algona%20WA%2098001).png)<br/>

<br/>
Two observations are missing entries for bedroom & bathroom. They are replaced by the average of bed & bath rooms of those houses in the same zip code and share the same price range.<br/>

![](https://github.com/jayyangsj/Storage/blob/master/Obs%20missing%20bed.png)<br/>

<br/>
==========================================================================

<br/>

> #### Model building: <br/>

Multi linear regression model is selected. <br/>
Residual plots and other plots of the fit.<br/>
<img src="https://github.com/jayyangsj/Storage/blob/master/Res%20vs%20Fitted%201.png" height="300" width="320">
<img src="https://github.com/jayyangsj/Storage/blob/master/RSR%201.png" height="300" width="320">
From the plot of residual vs fitted values, we can see a funnel shape which means this model requires transformation. 
From the square root of standardized residual vs fitted plot, we can see violation of homoscedasticity assumption. If variances of residuals have the same distribution, the line should be relatively flat. <br/>
<img src="https://github.com/jayyangsj/Storage/blob/master/Res%20vs%20Lev%201.png" height="300" width="320">
<img src="https://github.com/jayyangsj/Storage/blob/master/QQ%201.png" height="300" width="320"><br/>
No points are outside the red lines but there certainly many points that have much larger Cook's distance than the majority points. These 'standouts' will influence the regression model.<br/>
QQ plot indicates big problems, the model assumption of normality is not met.<br/>

Next step is to remove influence points, some leverage points that are also outliers, and maybe some outliers.<br/>
Influence points affect the model accuracy dramatically. Since there aren't many of them, they are removed. <br/>
Cook's Distance, DFBetas, DFfits, and other methods of ruling out unwanted points are employed. olsrr package is used for plotting. <br/>

Removed fit:<br/>


Model Transformation: <br/>
BoxCox graph to for optimal lamda:
<img src="https://github.com/jayyangsj/Storage/blob/master/BoxCox%20Plot.png" height="300" width="320"><br/>
<img src="https://github.com/jayyangsj/Storage/blob/master/Res%20vs%20Fit%20TR.png" height="300" width="320">
<img src="https://github.com/jayyangsj/Storage/blob/master/RSR%20Tr.png" height="300" width="320"><br/>

Model transformation was done using Box-Cox formula to find approximately optimal lambda at 0.1. Residual plots are no longer funnel shape after transformation. However, the red lines in both residual plots are still not flat enough due to influential and leverage points(outliers in predictors). <br/>
<img src="https://github.com/jayyangsj/Storage/blob/master/Res%20vs%20Lev%20Tr.png" height="300" width="320">
<img src="https://github.com/jayyangsj/Storage/blob/master/QQ%20Tr.png" height="300" width="320"><br/>
The QQ plot looks better but the tails are still obscuring the normality assumption. If it is normal, most points should lie very close to the line.<br/>
Depending on the goal of this analysis, outliers would be treated differently. I would try both replacing them with them mean within each city and the latter would be removing all of them. However, neither approaches are optimal in my opinion. There should a preferred way to determine which outliers to keep and which to eliminate.<br/>
To my intuition, if replacing all outliers with the mean, then our goal should be predicting the average of the bulk and not so interested in houses that are special. On the other hand, if we are interested in the average price predicted by a model that is robust to outliers, we should keep the outliers, not all of them but the cluster of outliers that are close to each other. <br/>

After removing several outliers, the newest QQ plot looks like this:

########################## INSERT IMAGE HERE #############################
Not all outliers are removed because I wish to build a model that is robust to outliers. <br/>


Model optimization.<br/>
The goal is to optimize the model to predict the average price of a house, so some of the predictor variables are removed in the model optimizing process, especially, the ones that are linearly correlated. They cause a bad case of multicollinearity. <br/>
On the other hand, it would make sense to keep most of the predictors if the goal is to determine which predictor variable contribute the most. This is better addressed in the Random Forest section because it has a very useful tool called 'feature importance' which effectively determines how much each variable matter to the response.<br/>

Outlier and Leverage diagnostic:
<img src="https://github.com/jayyangsj/Storage/blob/master/Outlier%20%26%20Leverage%20Diagnostics.png" ><br/>

Fit a new linear model after removing outliers and leverages points. Some of these points are possibly recorded incorrectly. From the diagnostic plot, removed points are extremely far from the cluster(most of them are outside the rectangles).<br/>

<br/>
Another round of plots to see how it is<br/>
# image here
# image here

Backward elimination<br/>
Removed Square_basement first because of it shows NA on the summary of fit<br/>

Removed date second because it has the highest p-value on the summary of fit<br/>

Removed year_renovated third(this might be treated differently later)<br/>



Prediction.<br/>
RMSE.<br/>
> sqrt(sum((y_pred - test_set$price))^2 / nrow(test_set))

***
<br/>

Alternative method: random forest regression<br/>
![](https://github.com/jayyangsj/Storage/blob/master/random%20forest%20plot.png)<br/>

Random forest has the least error when there are 94 decision trees.<br/>
> sqrt(forest$mse[which.min(forest$mse)])<br/>
<br/>
> forest_pred = predict(forest, newdata = test_set2)<br/>
> sqrt(sum((forest_pred - test_set2$price)^2) / nrow(test_set2))<br/>
<br/>
<br/>
The difference in RMSE is large. Random forest is much easier to implement in R and produces much more accurate predictions. 

Feature Importance through random forest
![](https://github.com/jayyangsj/Storage/blob/master/feature%20importance%20plot.png)


<br/>
***

````