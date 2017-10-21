Welcome to the BlackJack wiki!

This project was born fram wanting to make a simple one-line functional
Library for running BlackJack simulations.

## Getting started ##

To use this library its just as simple as running a single line.

```
play().then()
```

Congratulations you have successfully played a single game of blackjack!

### Printing ###

There is no use in playing blackjack if you don't know the outcome.
So we check the outcome by printing the statistics.

```
play()
  .then().print()

INFO  se.andolf.blackjack.api.Statistics - Statistics { wins = 0, losses = 1, rounds = 1 }
```

Im sorry but it looks like you lost that game.

### Run more BlackJack ###

If we want to run multiple rounds of blackjack we can do this in a single line.

```
play()
  .rounds(10)
  .then().print()

INFO  se.andolf.blackjack.api.Statistics - Statistics { wins = 3, losses = 7, rounds = 10 }
```