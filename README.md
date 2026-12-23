<div align="center">

<img src="assets/banner.svg" alt="python-by-example, by BOX² Studio" width="100%" />

**Learn Python by reading short programs that really run.**

</div>

25 lessons of about one minute, from the first variable to `async`, with the classic traps on the way.

**The output is real.** What you see under each lesson was printed by the code above it, and it is checked again on every change.

You need Python 3.10 or newer. Paste a lesson in a file, change something, run it again: that is how it sticks.


**The basics**

- [Variables and text](#variables-and-text)
- [Numbers](#numbers)
- [Conditions](#conditions)
- [Loops](#loops)
- [Functions](#functions)

**Keep things together**

- [Lists](#lists)
- [Dictionaries](#dictionaries)
- [Sets](#sets)
- [Build a list in one line](#build-a-list-in-one-line)
- [Two names, one list](#two-names-one-list)
- [Default values that remember](#default-values-that-remember)
- [Sort by anything](#sort-by-anything)
- [Count things](#count-things)

**Real programs**

- [Handle errors](#handle-errors)
- [Files](#files)
- [JSON](#json)
- [Classes](#classes)
- [Classes that only hold data](#classes-that-only-hold-data)
- [Generators](#generators)
- [Decorators](#decorators)
- [Dates](#dates)
- [Type hints](#type-hints)
- [Wait for several things at once](#wait-for-several-things-at-once)
- [Test your code](#test-your-code)
- [Run code only when the file is started](#run-code-only-when-the-file-is-started)

## The basics

### Variables and text

Put `f` before the quotes to insert values with `{}`. `:.2f` keeps two decimals.

```python
name = "Ada"
age = 36
price = 4.5

print(f"{name} is {age}")
print(f"Total: {price * 3:.2f} €")
print(name.upper(), len(name), name[0], name[-1])
```

```text
Ada is 36
Total: 13.50 €
ADA 3 A a
```

### Numbers

`/` always gives a decimal number. `//` drops the decimals and `%` is what remains.

```python
print(7 / 2, 7 // 2, 7 % 2, 2 ** 10)
print(int("42") + 1, float("2.5"), round(3.14159, 2))
print(1_000_000)  # underscores are only there for your eyes

# Decimals are not exact. Round them, or count money in cents.
print(0.1 + 0.2)
```

```text
3.5 3 1 1024
43 2.5 3.14
1000000
0.30000000000000004
```

### Conditions

Empty things (`""`, `0`, `[]`, `None`) count as false.

```python
age = 17

if age >= 18:
    print("adult")
elif 13 <= age < 18:  # comparisons can be chained
    print("teenager")
else:
    print("child")

cart = []
if not cart:
    print("the cart is empty")

print("yes" if age > 10 else "no")
```

```text
teenager
the cart is empty
yes
```

### Loops

Loop over things directly. You rarely need an index, and `enumerate` gives it when you do.

```python
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(fruit)

for number, fruit in enumerate(fruits, start=1):
    print(number, fruit)

print(list(range(5)), list(range(2, 10, 3)))

tries = 0
while True:
    tries += 1
    if tries == 3:
        break  # leaves the loop
print("stopped after", tries)
```

```text
apple
banana
cherry
1 apple
2 banana
3 cherry
[0, 1, 2, 3, 4] [2, 5, 8]
stopped after 3
```

### Functions

Arguments can have a default value, and you can name them when you call.

```python
def greet(name, greeting="Hello"):
    """This text shows up in help(greet)."""
    return f"{greeting}, {name}!"

print(greet("Ada"))
print(greet("Linus", greeting="Hi"))

def smallest_and_biggest(numbers):
    return min(numbers), max(numbers)

low, high = smallest_and_biggest([4, 1, 9])
print(low, high)

def total(*numbers):  # any number of arguments
    return sum(numbers)

print(total(1, 2, 3))
```

```text
Hello, Ada!
Hi, Linus!
1 9
6
```

## Keep things together

### Lists

An ordered list that can change. `[start:end]` takes a piece, without the end.

```python
numbers = [5, 3, 8]
numbers.append(1)
numbers.remove(3)
print(numbers, len(numbers), 8 in numbers)

letters = ["a", "b", "c", "d"]
print(letters[1:3], letters[:2], letters[-2:], letters[::-1])

print(sorted(numbers))  # a new list, numbers does not change
numbers.sort()          # changes numbers, and gives back None
print(numbers)
```

```text
[5, 8, 1] 3 True
['b', 'c'] ['a', 'b'] ['c', 'd'] ['d', 'c', 'b', 'a']
[1, 5, 8]
[1, 5, 8]
```

### Dictionaries

Find a value by its name. `[]` crashes when the key is missing, `.get()` does not.

```python
stock = {"apple": 3, "banana": 0}
stock["cherry"] = 12

print(stock["apple"], stock.get("kiwi", "unknown"))

for fruit, count in stock.items():
    print(fruit, count)

del stock["banana"]
print("banana" in stock, list(stock))
```

```text
3 unknown
apple 3
banana 0
cherry 12
False ['apple', 'cherry']
```

### Sets

No duplicates and no order, and very fast to search in.

```python
monday = {"Ada", "Linus"}
tuesday = {"Linus", "Grace"}

print(sorted(monday & tuesday))  # both days
print(sorted(monday | tuesday))  # at least one
print(sorted(monday - tuesday))  # only monday

print(len(set([1, 1, 2, 2, 2])))  # how many different values
```

```text
['Linus']
['Ada', 'Grace', 'Linus']
['Ada']
2
```

### Build a list in one line

Read it as "this, for each of those, if this". If it does not fit on one line, write a normal loop.

```python
prices = [5, 20, 12, 40]

print([p * 2 for p in prices])
print([p for p in prices if p > 10])
print({p: "cheap" if p < 15 else "expensive" for p in prices})
print(sum(p for p in prices if p > 10))
```

```text
[10, 40, 24, 80]
[20, 12, 40]
{5: 'cheap', 20: 'expensive', 12: 'cheap', 40: 'expensive'}
72
```

### Two names, one list

The classic trap: `=` does not copy a list, it gives it a second name.

```python
a = [1, 2]
b = a
b.append(3)
print(a)  # a changed too

a = [1, 2]
b = a.copy()
b.append(3)
print(a, b)
```

```text
[1, 2, 3]
[1, 2] [1, 2, 3]
```

### Default values that remember

A default value is created once, not at each call. Never use a list there: use `None`.

```python
def broken(item, basket=[]):
    basket.append(item)
    return basket

print(broken("apple"), broken("pear"))

def fixed(item, basket=None):
    if basket is None:
        basket = []
    basket.append(item)
    return basket

print(fixed("apple"), fixed("pear"))
```

```text
['apple', 'pear'] ['apple', 'pear']
['apple'] ['pear']
```

### Sort by anything

`key` is a function that says what to compare.

```python
players = [("Ada", 90), ("Linus", 75), ("Grace", 90)]

print(sorted(players, key=lambda p: p[1]))

# Best score first, then by name
print(sorted(players, key=lambda p: (-p[1], p[0])))
print(max(players, key=lambda p: p[1])[0])
```

```text
[('Linus', 75), ('Ada', 90), ('Grace', 90)]
[('Ada', 90), ('Grace', 90), ('Linus', 75)]
Ada
```

### Count things

`Counter` counts, `defaultdict` groups. Both save you an `if` in a loop.

```python
from collections import Counter, defaultdict

votes = ["cat", "dog", "cat", "bird", "cat", "dog"]
count = Counter(votes)
print(count.most_common(2))

groups = defaultdict(list)  # a missing key starts as an empty list
for word in ["apple", "avocado", "banana"]:
    groups[word[0]].append(word)
print(dict(groups))
```

```text
[('cat', 3), ('dog', 2)]
{'a': ['apple', 'avocado'], 'b': ['banana']}
```

## Real programs

### Handle errors

Catch the exact error you expect, never everything: a bare `except:` also hides your typos.

```python
def read_age(text):
    try:
        return int(text)
    except ValueError:
        print(f"{text!r} is not a number")
        return None

print(read_age("36"))
print(read_age("abc"))

def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("not enough money")
    return balance - amount

try:
    withdraw(10, 50)
except ValueError as error:
    print("refused:", error)
```

```text
36
'abc' is not a number
None
refused: not enough money
```

### Files

`pathlib` does it in one line. For a big file, read it line by line with `with`.

```python
from pathlib import Path

path = Path("notes.txt")
path.write_text("first\nsecond\n", encoding="utf-8")
print(path.read_text(encoding="utf-8").splitlines())

with open(path, "a", encoding="utf-8") as file:  # "a" adds at the end
    file.write("third\n")

with open(path, encoding="utf-8") as file:
    for line in file:
        print(line.strip())

print(path.exists(), path.suffix, Path("no.txt").exists())
```

```text
['first', 'second']
first
second
third
True .txt False
```

### JSON

Saves lists and dictionaries as text. Keys always come back as text, even numbers.

```python
import json

player = {"name": "Ada", "level": 7, "items": ["sword"], "pet": None}

text = json.dumps(player)
print(text)

back = json.loads(text)
print(back["items"][0], back == player)
print(json.loads(json.dumps({1: "one"})))
```

```text
{"name": "Ada", "level": 7, "items": ["sword"], "pet": null}
sword True
{'1': 'one'}
```

### Classes

`__init__` runs when you create the object. `self` is the object itself.

```python
class Player:
    def __init__(self, name):
        self.name = name
        self.health = 100

    def hit(self, damage):
        self.health = max(0, self.health - damage)

    def __repr__(self):  # what print shows
        return f"<{self.name}: {self.health}>"

class Knight(Player):  # everything a Player has, plus this
    def hit(self, damage):
        super().hit(damage // 2)

ada, bors = Player("Ada"), Knight("Bors")
ada.hit(30)
bors.hit(30)
print(ada, bors)
```

```text
<Ada: 70> <Bors: 85>
```

### Classes that only hold data

`dataclass` writes `__init__`, `__repr__` and `==` for you.

```python
from dataclasses import dataclass, field

@dataclass
class Order:
    product: str
    count: int = 1
    tags: list[str] = field(default_factory=list)

first = Order("book")
print(first)
print(first == Order("book"), Order("pen", 3).count)
```

```text
Order(product='book', count=1, tags=[])
True 3
```

### Generators

`yield` gives values one at a time. Only what you ask for is computed, so it can even be endless.

```python
from itertools import islice

def countdown(n):
    while n > 0:
        yield n
        n -= 1

print(list(countdown(3)))

def even_numbers():
    n = 0
    while True:
        yield n
        n += 2

print(list(islice(even_numbers(), 5)))
```

```text
[3, 2, 1]
[0, 2, 4, 6, 8]
```

### Decorators

A function that wraps another one. Here, it retries when something fails.

```python
import functools

def retry(times):
    def decorator(function):
        @functools.wraps(function)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return function(*args, **kwargs)
                except ConnectionError:
                    print(f"attempt {attempt} failed")
            raise ConnectionError(f"gave up after {times} attempts")
        return wrapper
    return decorator

calls = 0

@retry(times=3)
def download():
    global calls
    calls += 1
    if calls < 3:
        raise ConnectionError
    return "done"

print(download())
```

```text
attempt 1 failed
attempt 2 failed
done
```

### Dates

Subtracting two dates gives a duration.

```python
from datetime import date, datetime, timedelta

launch = date(2026, 12, 25)
print(launch.strftime("%d/%m/%Y"), launch.isoformat())
print((launch - date(2026, 12, 1)).days, "days")
print(launch + timedelta(weeks=1))
print(datetime.strptime("2026-12-25 18:30", "%Y-%m-%d %H:%M").hour)
```

```text
25/12/2026 2026-12-25
24 days
2027-01-01
18
```

### Type hints

Python does not check them when it runs. Your editor does, and tells you before you run.

```python
def average(numbers: list[float]) -> float | None:
    if not numbers:
        return None
    return sum(numbers) / len(numbers)

print(average([1, 2, 6]), average([]))
```

```text
3.0 None
```

### Wait for several things at once

Three waits of 0.1 second take 0.1 second in total, not 0.3.

```python
import asyncio
import time

async def download(name):
    await asyncio.sleep(0.1)
    return f"{name} ready"

async def main():
    start = time.perf_counter()
    print(await asyncio.gather(download("a"), download("b"), download("c")))
    print("faster than one by one:", time.perf_counter() - start < 0.29)

asyncio.run(main())
```

```text
['a ready', 'b ready', 'c ready']
faster than one by one: True
```

### Test your code

Save it as `test_shop.py` and run `python -m unittest`. Here the test runs itself.

```python
import unittest

def discount(price, percent):
    if not 0 <= percent <= 100:
        raise ValueError("percent must be between 0 and 100")
    return price * (100 - percent) / 100

class TestDiscount(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(discount(50, 10), 45)

    def test_refuses_nonsense(self):
        with self.assertRaises(ValueError):
            discount(50, 150)

result = unittest.TextTestRunner(verbosity=0, stream=open("log.txt", "w")).run(
    unittest.defaultTestLoader.loadTestsFromTestCase(TestDiscount))
print(result.testsRun, "tests,", len(result.failures), "failures")
```

```text
2 tests, 0 failures
```

### Run code only when the file is started

Lets others import your functions without running the whole program.

```python
import sys

def main():
    print("arguments:", sys.argv[1:])

if __name__ == "__main__":
    main()
```

```text
arguments: []
```

## What next

Build something small that you want to use. When it crashes, [errors-explained](https://github.com/Babouche06610/errors-explained) tells you what the message means. To see how famous tools work inside, read [tiny-from-scratch](https://github.com/Babouche06610/tiny-from-scratch).

Something is unclear, or a lesson is missing? [Tell us](https://github.com/Babouche06610/python-by-example/issues/new). Lessons live in `lessons/`, and `python3 build.py` runs them all and writes this page.

If a lesson helped you, a star helps the next person find it.

---

**The BOX² Studio team:** Babouche (founder, lead developer) · killian.maro (co-lead developer) · slimecarlate (CMO) · SirMacFrog (designer) · lilayo (administrator)

Made by [BOX² Studio](https://github.com/Babouche06610) · [Discord](https://discord.gg/krqDb83zG6) · [Support us](https://buymeacoffee.com/box2studio) · MIT license
