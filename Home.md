This project was born fram wanting to make a simple one-line functional
Library for running BlackJack simulations.

## Getting started ##

To use this library its just as simple as running a single line.

```
play();
```

Congratulations you have successfully played a single game of blackjack!

### Print the Outcome ###

There is no use in playing blackjack if you don't know the outcome.
So we check the outcome by printing the results.

```
play().print();

Prints:
{
  "game" : {
    "rounds" : 1,
    "hands" : 1,
    "losses" : 1
  }
}
```

Im sorry but it looks like you lost that game.

### Multiple rounds ###
If we want to run multiple rounds of blackjack we can do this in a single line by adding some settings.

```
settings().
    rounds(10).
play().
   print();

Prints:
{
  "game" : {
    "rounds" : 10,
    "hands" : 10,
    "wins" : 3,
    "losses" : 7
  }
}
```

### Multiple players ###
By default when you run a game of BlackJack it will generate one player
for you vs the dealer. But you can run a simulation with multiple players

```
settings().
    players(2).
play().
   print();

Prints:
{
  "game" : {
    "rounds" : 2,
    "hands" : 2,
    "losses" : 1,
    "wins" : 1
  }
}
```

