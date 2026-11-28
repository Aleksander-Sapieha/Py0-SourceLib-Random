# Python Minimal SourceLib.random module

This is a module for [Python Minimal](https://github.com/Aleksander-Sapieha/cpython-minimal), that adds randomness

### Note that if the user uses the same seed twice, then they get the same result. Remember that when coding!

## Using the library

First import the library into your project. 

```py
import SourceLib.random as random
```

After that, initialize the randomness with a seed.

```py
example = random.Random(123)
```

And now you can use the functions:

```py
def percent_roll(self) -> float: # rolls a random number between 0 and 1
def range_roll(self, minimum: int, maximum: int) -> int: # Rolls a number between minimum and maximum
def chance(self, percent: float) -> bool: # returns either true or false, depending on the seed
def seed(self) -> int: # returns the seed
def set_seed(self, seed) -> bool: # changes the seed to a new one. Returns false if the action failed
def roll_seed(self) -> bool: # changes the seed to a random new one
```
