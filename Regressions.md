Regression is the base for finding any relation in data. We all have been familiar with it. The very basic form is linear regression in the form of a line. but the is also multiple linear regression where Y (dependant variable) can be written as a function for more than one independent variable (X1, X2, etc).
 
It can happen sometimes that the relation in data can not be shown in the form of a line but rather there is some curve (Called polynomial regression).
In the following Figure, you see the difference between linear regression and Polynomial regression, [source](https://medium.datadriveninvestor.com/complete-guide-on-linear-regression-vs-polynomial-regression-with-implementation-in-python-964c64c28aa8) 

[[https://github.com/SoheylaMirshahi/Machine-Learning-Explained/blob/main/Regression.png|alt=octocat]]


## Name of regressions by their degree: <br>
 Degree 0 – constant<br>
 Degree 1 – linear , Linear_model = lm(y ~ x)<br>
 Degree 2 – quadratic, Quadratic_model = lm(y ~ x + x^2)<br>
 Degree 3 – cubic, Cubic_model = lm(y ~ x + x^2 + x^3)<br>

The higher the degree the more curvature we add to the model.

## Non_linear regression: <be>
dependant variable (Y) must be a nonlinear function of the independent variable(X). It means sometimes X has a higher degree, sometimes it is in the power itself, etc. simply it is not very normal as we use to see it. it means that the regression is non-linear.


## Finding the parameters of a regression model: <be>
Using the **least square method** one can find the parameters of independent variables. BUT ONLY if the regression is linear. For non-linear regression, there is another story as it is harder.

## How to find if the problem at hand is linear or non-linear: <be>
The first simple thing is to visualize the data. the dependant to non-dependant scatter plot. 
secondly, we can measure the correlation for each pair, if the correlation is higher than 0.7 it means that the model should be linear.

## so what if we figure out that the data shows non-linear behaviour : <be>
in this case, we have few choices. Very often practitioners try to transform the data so somehow the linear modeling would fit, but there are other options such as fitting polynomial regression.
 