# Hello traders! Here's how you can download the sources and run the program from terminal

## Prerequisites
1. Git (to support git commands in terminal like 'git clone', etc.)
2. Java JDK (version 1.8)
3. Apache Maven (to build from command line)

## Getting sources
'''
git clone https://github.com/tomaszbabiuk/console-trader.git
'''

## Building
'''
cd console-trader
mvn install
'''
## Running
'''
java -jar ./target/org.consoletrader-0.1-jar-with-dependencies.jar [program arguments here]
'''
