# Welcome to the console-trader wiki!
The goal of this project is to automate common trading tasks by running  a bunch of trading scripts. The project is fully transparent and no sensitive api keys are stored. The code is open sourced and everyone is welcome to contribute. Every trading task is encapsulated in one command line (for future scripting).

# Use at your own risk
Console-trader is a work in progress. Use this software at your own risk. Always do your diligence before investing!


# For developers
* [Getting started for developers](Getting-started-(for-developers))
* [How to contribute](How-to-contribute%3F)

# For end-users
* [Getting started for traders](Getting-started-(for-traders))

# What can you do with console trader?
* -task:**wallet** - prints list of assets (portfolio/wallet)
* -task:**marketbuy([pair]|[value])** - places market buy order on specific pair
        -task:marketsell([pair]|[value]) - places market sell order on specific pair
        -task:pushoveralert([apiKey]|[userId]|[message]) - sends push notification using pushover service

        -task:marketcapabove([pair]|[threshold]) - exits 0 if market cap value is above threshold, otherwise exits 1
        -task:marketcapabelow([pair]|[threshold]) - exits 0 if market cap value is below threshold, otherwise exits 1

        -task:balanceabove([currency]|[threshold]) - exits 0 if balance of specified currency is above threshold, otherwise exits 1
        -task:balanceabelow([currency]|[threshold]) - exits 0 if balance of specified currency is below threshold, otherwise exits 1

        -task:bestoversoldrsi([pair]|[rsi advance]|[min short gain]|[min loss]) - exits 0 if current rsi of specified pair is below best calculated overbought rsi value (plus "rsi advance" as a correction), otherwise exits 1
              you can also provide min short gain (in percent) and min loss (also in percent) in order to deepen the analysis
        -task:bestoverboughtrsi([pair]|[rsi advance]) - exits 0 if current rsi of specified pair is above best calculated oversold rsi value (minus "rsi advance" as correction), otherwise exits 1

        -task:minprofit([pair]|[last buying amount to consider]|[return of investment threshold] - exits 0 if return of investment is above threshold, otherwise return 1


# Notifications
* [Pushover notifications configuration](Push-messaging-configuration)