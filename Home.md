Welcome to the BlackJack wiki!

This project was born fram wanting to make a simple one-line functional
Library for running BlackJack simulations.

## Getting started ##

To use this library its as simple as running a single line

```
play().then()
```

And you have successfully played a single game of blackjack!

But there is no use of playing blackjack if you didn\t know the outcome.
So  we check the outcome by printing the statistics object.

```
play()
  .then().print()

INFO  se.andolf.blackjack.api.Statistics - Statistics { wins = 0, losses = 1, rounds = 1 }
```

If we want to run multiple rounds of blackjack we can do this in a single line.

```
play()
  .rounds(10)
  .then().print()

INFO  se.andolf.blackjack.api.Statistics - Statistics { wins = 3, losses = 7, rounds = 10 }
```