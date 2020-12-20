During the feature creation process, 372 features were created. It is important to go through them and see how well they perform in predicting if a team will win a game. In order to do this, I calculated three tests to evaluate how well the features perform.

1. Logistic Regression <br>
2. Difference in Mean of Response <br>
3. Random Forest Importance <br>

The resulting statistics and plots are included in the table, "Results Table" when the code is run. A snippet of the table is below:
![](https://lh3.googleusercontent.com/J94RfPsDngYCJUPrqiHfzEo423MIG-CIKh2wawfcxujHIlupbCgZ4h-XSkbgy8ovLcw12atuoJV0_OcOu-x17uU0R4RlmO_pwdgG5gAFDGt3__NnBdOVQFn6vQ9kx9h8CEY7g46tYw=w2400)

## Logistic Regression <br>

For each potential predictor variable I conducted a logistic regression with the predictor being the explanatory variable and the home team wins variable being the response. <br>

This results in a t-score and a p-value. Generally, high t-scores and low p-values mean that there is a large relationship between changes in the predictor variable and changes in the response variable.