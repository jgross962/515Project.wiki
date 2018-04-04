Initially, we are trying to clean our data up so that we have dataframes of average ratings and labels that indicate whether the stock outperformed the market

This is what we've done:

1. We collected and structured all of our necessary data. We downloaded daily stock price data for all of the Dow30 companies, then calculated the daily return for each stock. We then obtained all of the ratings for each of these companies (which are provided on a monthly basis). Daily price data for the NASDAQ index is also downloaded to us as a benchmark. 
2. We used the package quandl to calculate and store the average NASDAQ returns for the months of Jan, Feb and March 2018.
3. Then, we aggregated all of the ratings for each stock into an average monthly rating.
4. Next, we calculated the month return for each stock
5. After, we created 3 dataframes--one for each month--composed of average reviews along with a positive or negative one, which indicates whether the stock outperformed the market that month. We used our calculations from step 4 to determine these values.
6. We then used the Jan and Feb data to build a logistic regression model to determine the correlation of average review score with whether the stock outperformed the market. 
7. We performed 10 fold cross validation using those 2 months and accomplished an average train score of about 70%
8. Lastly, we tested our model on data from March, and achieved a success rate of 57%

Problems: None.
