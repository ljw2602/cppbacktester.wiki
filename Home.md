Welcome to the cppbacktester wiki!

### Introduction
- This is trading algorithm backtesting platform written in C++
- This is based(?) on Hudson (Hudson link)

### Features
- Incorporate action (split, dividend) data (Datareader link)
- Chronological backtesting
    - Problem: v.1 runs asset by asset, so it sometimes travels back in time (weak form of look-ahead bias)
    - Prevents look-ahead bias
    - Throws an exception when the requested execution's date is not latest; app/AATrader example no longer works as is
- EODBalanceSet class
    - Problem: v.1 only considers the return of each position from the entering & exit prices, so it can place unlimited amount of orders (= infinite capital)
    - Introduces brokerage account concept to track the account balance in dollars
    - Initializes initial capital, and consequently updates the cash balance and the value of open positions every day
    - Throws an exception when the balance goes to negative after the requested execution
    - Enables to calculate more interesting statistics such as beta and alpha
- next 