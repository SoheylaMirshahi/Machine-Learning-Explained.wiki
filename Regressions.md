Regression is the base for finding any relation in data. We all have been familiar with it. The very basic form is linear regression in the form of a line. but the is also multiple linear regression where Y (dependant variable) can be written as a function for more than one independent variable (X1, X2, etc).
 
It can happen sometimes that the relation in data can not be shown in the form of a line but rather there is some curve (Called polynomial regression).
In the following Figure, you see the difference between linear regression and Polynomial regressions.
![](https://static.wixstatic.com/media/2d2ac8_52b733aca9e24d17839e87c2492dd634~mv2.png/v1/fill/w_740,h_381,al_c,lg_1,q_90/2d2ac8_52b733aca9e24d17839e87c2492dd634~mv2.webp)
 Name of regressions by their degree: 
 Degree 0 – constant
 Degree 1 – linear , Linear_model = lm(y ~ x)
 Degree 2 – quadratic, Quadratic_model = lm(y ~ x + x^2)
 Degree 3 – cubic, Cubic_model = lm(y ~ x + x^2 + x^3)

The higher the degree the more curvature we add to the model.
````
 import numpy as np
import matplotlib.pyplot as plt

def estimate_coef(x, y):
	# number of observations/points
	n = np.size(x)

	# mean of x and y vector
	m_x = np.mean(x)
	m_y = np.mean(y)

	# calculating cross-deviation and deviation about x
	SS_xy = np.sum(y*x) - n*m_y*m_x
	SS_xx = np.sum(x*x) - n*m_x*m_x

	# calculating regression coefficients
	b_1 = SS_xy / SS_xx
	b_0 = m_y - b_1*m_x

	return (b_0, b_1)

def plot_regression_line(x, y, b):
	# plotting the actual points as scatter plot
	plt.scatter(x, y, color = "m",
			marker = "o", s = 30)

	# predicted response vector
	y_pred = b[0] + b[1]*x

	# plotting the regression line
	plt.plot(x, y_pred, color = "g")

	# putting labels
	plt.xlabel('x')
	plt.ylabel('y')

	# function to show plot
	plt.show()

def main():
	# observations / data
	x = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
	y = np.array([1, 3, 2, 5, 7, 8, 8, 9, 10, 12])

	# estimating coefficients
	b = estimate_coef(x, y)
	print("Estimated coefficients:\nb_0 = {} \
		\nb_1 = {}".format(b[0], b[1]))

	# plotting regression line
	plot_regression_line(x, y, b)

if __name__ == "__main__":
	main()
