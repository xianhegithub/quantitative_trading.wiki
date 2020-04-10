## Understanding Bid and Ask
Bid: if you want to buy stocks, you need to bid a high price such that others are willing to sell the stocks to you. The higher the better.
Ask: I want to sell stocks, I will ask for the lowest price to attract the buyers. So the best Ask is the lower the better.

The Ask price is higher than the bid price because market maker can buy stocks from a person that selling at a higher price and then sell the stocks with a lower price to the person who will buy. This price difference is called the spread. If the price is the same, no one willing to do this stock exchange because the market maker is not going to earn anything.

## Easy-to-remember phrase
“The best sell price the ask; The best buy price, the bid”\
_#1 The above sentence has confused the shit out of me._\
_#1 Here is what I took from the other tutorial._\
_#1 *Bid price - the price you'll receive as a seller._\
_#1 *Ask price - the price you'll pay as a buyer._

“Ask price is higher than the bid price”\
“BHAL”-Bid High; Ask Low will be executed first.

## Limit Order Book
1. Electric Exchange basic: LOB + matching algorithm.
2. LO will be added to the LOB according to the price and time priority.

## Execution of the Market Order (MO)
Assume sell order comes in:

1. Check the best bid overall venues in all exchanges.
2. Execute the order according to the volume of the best bid.
3. If there is volume left, find the next best bid among all venue in all exchanges. –> (order protection rules to ensure MOs get the best possible execution.)

Sell MO will consume the buy LO to lower the depth of the buy LO aka hit the bid.\
Buy MO will consume the sell LO to reduce the depth of the sell LO aka lift the offer, lift the price.

## Tick Size in LOB
1. US: for stock price > $1, tick is $0.01
2. EU: different exchange might have different ticks: € 0.001 to €0.05

## Price of the Asset
Midprice is used to proxy for the true underlying price of the asset.\
Micro-price as a more subtle proxy for the asset’s transaction cost-free price.\
![img](http://latex.codecogs.com/svg.latex?%7B%5Crm%20Microprice%7D_t%20%3D%20%5Cfrac%7BV_t%5Eb%7D%7BV_t%5Eb%2BV_t%5Ea%7D%20P_t%5Ea%20%2B%20%5Cfrac%7BV_t%5Ea%7D%7BV_t%5Eb%2BV_t%5Ea%7D%20P_t%5Eb)

## Issue list:
- [ ] #1
