We are making good overall progress on our project. We have generally acquired all of our data and implemented some simpler models. We have not yet faced any major problems. 

This is what we've done:

1. We collected and structured all of our necessary data. We downloaded daily stock price data for all of the Dow30 companies, then calculated the daily return for each stock. We then obtained all of the Morningstar Analyst ratings for each of these companies (which are provided on a monthly basis). Ratings are then aggregated for each stock, into an average monthly rating value. Daily price data for the NASDAQ index is also downloaded to use as a benchmark. Returns for the NASDAQ are calculated as well. We are focusing on the months of Jan, Feb and March 2018, since those are the months we have available stock ratings.
2. We built a logistic regression model. We created 3 dataframes per company--one for each month--composed of average reviews along with a positive or negative 1, which indicates whether the stock outperformed the market that month. If a stock outperforms the market, it indicates that it had a higher return then the NASDAQ index (since we are using NASDAQ as a benchmark for the market). We then used the Jan and Feb data to build a logistic regression model to determine the correlation of average review score with whether the stock outperformed the market (Jan and Feb are training data). We performed 10-fold cross-validation using those 2 months and accomplished an average train score of about 70%. Lastly, we tested this model on our data from March, and achieved a success rate of 57%. Note that this is not really "Bayesian" logistic regression. We are implementing this for comparison, to see if a Bayesian model outperforms the classical one (and if either is useful).

Problems: None so far.

What we need to do: 

1. We are working on a Bayesian Logistic Regression now. In this model, we will still try to regress on the stock performance (whether a stock outperformed the market), but now we will use the ratings to determine parameters for a Gaussian Prior. We will assume that the ratings denote the prior mean.

2. We will also derive a few posterior and respective predictive distributions, using a few different logical models. For example, we will try to implement a Bernoulli/binomial model with a Gaussian prior on the probability parameter. 

3. (Time Dependent) We will possibly explore adding other features into our regression models. 