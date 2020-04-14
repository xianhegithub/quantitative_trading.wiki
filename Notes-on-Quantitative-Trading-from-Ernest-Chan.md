This is just a short reading note on the book Quantitative Trading. The book is a general introduction on the whole business of **retail** algorithmic trading, i.e., when the trading team has only one or several people, managing a small amount of money, for example in the order of $100,000. The book covers trading strategies, trading infrastructure (backtest and execution platform) and risk management. 

In this note, I'll highlight important concepts that we should all know and write down their corresponding page numbers in the book.

## 1. Trading strategies
### 1.1 Where to find them
Academics and trading blogs on page 10. Trading blogs are of particularly high value to the author. It also facilitates communication with other traders. We should reconsider starting a blog.
### 1.2 Evaluate them
![img](http://latex.codecogs.com/svg.latex?%7B%5Crm%20Information~Ratio%7D%20%3D%20%5Cfrac%7B%5Crm%20Average~of~Excess~Return%7D%7B%5Crm%20Standard~Deviation~of~Excess~Returns%7D%2C)\
As the information ratio (Sharpe ratio) is probably the most important metric, I copied two examples from [Wikipedia](https://en.wikipedia.org/wiki/Sharpe_ratio) to better explain it.
#### Example 1
Suppose that you currently are invested in a portfolio with an expected return of 12% and a volatility of 10%. The risk-free rate of interest is 5%. What is the Sharpe ratio?

The Sharpe ratio is:![img](http://latex.codecogs.com/svg.latex?%5Cfrac%7B0.12-0.05%7D%7B0.1%7D%3D0.7)
#### Example 2
For an example of calculating the more commonly used _ex-post_ Sharpe ratio - which uses _realized_ rather than _expected_ returns - based on the contemporary definition, consider the following table of weekly returns.

Date | Asset Return | S&P 500 total return | Excess Return
------------ | ------------- | ------------- | -------------
7/6/2012 | -0.0050000 | -0.0048419 | -0.0001581
7/13/2012 | 0.0010000 | 0.0017234 | -0.0007234
7/20/2012 | 0.0050000 | 0.0046110 | 0.0003890

We assume that the asset is something like a large-cap U.S. equity fund which would logically be benchmarked against the S&P 500. The mean of the excess returns is -0.0001642 and the (sample) standard deviation is 0.0005562248, so the Sharpe ratio is -0.0001642/0.0005562248, or -0.2951444.

Maximum drawdown and Maximum drawdown duration are the other two important metrics to evaluate a trading strategy. They are better explained using graphs, see page 20.

### 1.3 Potential pitfalls
transaction cost, data-snooping bias (overfitting), and survivorship bias (page 24).

## 2. Trading infrastructure
The book's chapters on trading infrastructure are a bit outdated. However, the issues to consider when setting up the infrastructure are still valid. I have sketched the trading infrastructure in [another blog](https://github.com/xianhegithub/quantitative_trading/wiki/Algorithmic-trading-system-home-office--the-preliminary-thoughts).

## 3. Risk management
This chapter is about how to calculate optimal capital allocation and leverage using the **Kelly formula**. Apart from the core trading strategy, this is probably the most important aspect of algorithmic trading.\
The Kelly formula for stocks is explained on page 96. Note that the optimal capital allocation and leverage should be updated after every trading period. We should probably search for a modern version of the Kelly formula since the book was written 10 years ago.

