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
when the degree of the independent variables is higher than one; it means that the regression is non-linear.


## Finding the parameters of a regression model: <be>
Using the **least square method** one can find the parameters of independent variables. BUT ONLY if the regression is linear. For non-linear regression there is another story as it is harder.

