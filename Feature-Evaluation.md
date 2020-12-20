During the feature creation process, 372 features were created. It is important to go through them and see how well they perform in predicting if a team will win a game. In order to do this, I conducted three tests to evaluate how well the features perform.

1. Logistic Regression <br>
2. Difference in Mean of Response <br>
3. Random Forest Importance <br>

These metrics can be used to select out weak predictors. Features that are not good predictors may end up reducing the accuracy of the prediction. The resulting statistics and plots are included in the table, "Results Table" when the code is run. A snippet of the table is below:
![](https://lh3.googleusercontent.com/J94RfPsDngYCJUPrqiHfzEo423MIG-CIKh2wawfcxujHIlupbCgZ4h-XSkbgy8ovLcw12atuoJV0_OcOu-x17uU0R4RlmO_pwdgG5gAFDGt3__NnBdOVQFn6vQ9kx9h8CEY7g46tYw=w2400)

## Logistic Regression <br>

For each potential predictor variable I conducted a logistic regression with the predictor being the explanatory variable and the home team wins variable being the response. <br>

This results in a t-score, a p-value, and a regression plot. When looking at the plot, steeper regression lines generally mean that there is a large relationship between changes in the predictor variable and changes in the response variable. High t-scores and low p-values indicate that the effect of changing the predictor variable on the outcome variable is significantly different than zero. In the example regression plot seen below, increasing the home team's average total walks by 200 in relation to the away team leads to around a 10% increase in the home team's chance of winning. <br>

![](https://lh3.googleusercontent.com/gSyoOGvqMZrZhSXnXk3z0MUt-3TrSL6JV8dcFuKz5PezoFeB_XLCOfx7v_ccJ8Qbf_yFb0d9E22uDmKMevCaodAtHWIMN1H-Vv4vHObKHOyr7LPO6V-8egTgSbxipVFW-LmXN4dS_A=w2400)


## Difference in Mean of Response

The Difference in Mean of Response is a measure of the difference in the mean of the response variable for different subsets of the predictor. In the plot below the green line shows the total population mean of the response variable, the blue bars shows the number of instances of the predictor variable within each equally spaced bin, and the red line shows the mean of the response variable within each binned subsample of the predictor variable. Again, a steep red line indicates a strong predictive relationship between the predictor and the response. It is important to focus on the areas of the plot with more observations. In the below plot, the bulk of the observations are between 3.5 and 6 run and the mean of the bins in this range changes drastically, indicating a strong predictor.

![](https://lh3.googleusercontent.com/SmgjptCE3kKe6GRIxyF8OMqnCzYwbknJog9rTOiuMeuCAo7ltSaBS_VnWt36MnAMKDFrmEofNOj40OmR2KpynFjKPY9iyG92_q0xw9lDsQ-8H2JlG_rF57WwAWasTN8JtdVpoehXvw=w2400)

## Random Forest Importance

Finally, a random forest classifier uses all of the created variables to predict the outcome of the game. The classifier creates weights for each variable, the higher the number, the more weight that variable has in the prediction. Higher random forest importance metrics indicate stronger predictors.