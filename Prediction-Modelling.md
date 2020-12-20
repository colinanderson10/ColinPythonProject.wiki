I use all 372 features in both a logistic regression and random forest classification. <br>

First I segmented the data. 80% of the data was used to train the models, while the last 20% was used to test how well the models performed. <br>

The results are presented in the Models Table table, seen below. 

![](https://lh3.googleusercontent.com/He7xwzZSTeu5HRpq9gAeqGJVNG1n0j0LKhiEM_JuB_pWeifcQUU-zklD8Egs9wcC50bEEmVmt49UY_5BpeYfzP_t-XR5Af-dCDeXfHLzwiGxBCY1DUlrOtf8XxIo4x3GnhFHkoBchQ=w2400) 

<br>
The accuracy measure indicates how well the models predictions aligned with the actual results in the test data. I created Confusion Matrices in order to better visualize the accuracies, an example of which is below. <br>

![](https://lh3.googleusercontent.com/fpYe21CE9BQjc4XKi2PoTb6wciIeQUSUXN6Wo4rFDnkUOwA1Dxf5ISaHKSCFO0znCPui-1_4QpJD4jXnb9sbpF6QXoK5rQLXw8WyV2_8oBHZeWAD5q7jfC391MiYBjdx55a3MeAdEw=w2400)

<br> The Random Forest Model was accurate 58% of the time, which is better than than the 54% success rate when only picking the home team to win. The Confusion Matrix shows that the model does a pretty good job in predicting accurate wins, however this may because the model over predicts the home team winning in general. The model has more false wins than both true loses and false losses.

## Potential Improvements

To better improve the predictive performance, I would like to spend more time on feature selection. I have not yet gone through all the results and plots to eliminate features from any model. Secondly, I would like to add more models, and calibrate the Random Forest Model to produce better results