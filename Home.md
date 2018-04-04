Initially, we are trying to clean our data up so that we have dataframes of average ratings and labels that indicate whether the stock outperformed the market

This is what we've done:

1. We sorted all our data as well as rating files
2. We used the package quandl to calculate and store the average NASDAQ returns for the months of Jan, Feb and March.
3. Then, we calculated the average rating for each stock we're considering for each month
4. Next, we calculated the month return for each stock
5. After, we created 3 dataframes--one for each month--composed of average reviews along with a positive or negative one, which indicates whether the stock outperformed the market that month. We used our calculations from step 4 to determine these values.
6. We then used the Jan and Feb data to build a logistic regression model to determine the correlation of average review score with whether the stock outperformed the market. 
7. We performed 10 fold cross validation using those 2 months and accomplished an average train score of about 70%
8. Lastly, we tested our model on data from March, and achieved a success rate of 57%
