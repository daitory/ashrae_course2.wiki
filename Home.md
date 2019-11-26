Hello Guys!,

    As I stated before, the  problem is effectively a Time series but multiple factors (depending on variables , Temperature, wind direction , among others) .  This is a kind of Dynamic Models.  (Where you have a variable X , at a specific time t and want to predict a continue variable Y). 


To solve this there are different approaches (obviously this kind is multivariate).

1) We could try to group buildings by common characteristics (cities, year of construction, etc) that can be easily mapped to a more homogeneous response , then we can try to predict the energy consumption (metered _ reading) of a set of time series (of the groups- homogeneous inside and heterogeneous among other groups)

2) We can try to use the tree based solutions to deploy a much more efficient solution: like Cart trees - specifically Regression Trees  or gradient type trees - (XGBM , light GBM,etc)

Which ever that would be our model (could be a competition between them, the minor differences observated RMSLE   -Root Mean Squared Logarithmic Error / MAE , MAPE  )

In order to create a good fit , the filling of variables is critical as long as the creation of new features (that can serve to create similarities or dissimilarities / Compare the structures)