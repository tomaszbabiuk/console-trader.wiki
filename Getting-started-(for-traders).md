Hello traders! The work on console-trader just started. There's no official release yet but to use the project you can download the sources, compile and trade from terminal.

## Prerequisites
1. Git (to support git commands in terminal like 'git clone', etc.)
2. Java JDK (version 1.8)
3. Apache Maven (to build from command line)

## Getting sources
```
git clone https://github.com/tomaszbabiuk/console-trader.git
```

## Building
```
cd console-trader
mvn install
```

## Running
```
java -jar ./target/org.consoletrader-0.1-jar-with-dependencies.jar [program arguments here]
```