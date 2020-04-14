An algorithmic trading system consists of three parts:

* Data feed, backtest and interactive brokerage software
* Trading strategies
* Computing platform

To my understanding, in a trading company, the three components are constantly maintained by quantitative developers, quantitative researchers and the IT support team, respectively. It is clearly an immense workload if one tries to build an algorithmic trading system to a certain standard by himself. Collaboration is the only way. Thus, the whole system will require remote accessibility. Moreover, trading strategies should be on Github to facilitate version control, issue report and reconciliation.

After some preliminary research, we have decided on the following for each component:

* Data feed, backtest and interactive brokerage software: QuantRocket
* Trading strategies: python based
* Computing platform: Microsoft Azure

Every area needs a lot of investigation for the whole system to run smoothly and economically.