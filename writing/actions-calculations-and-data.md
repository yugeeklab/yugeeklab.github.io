---
layout: portfolio-article
title: 'Functional Programming: Actions, Calculations, and Data'
date: 2023-02-26T09:35:18.484Z
permalink: /writing/actions-calculations-and-data/
translation_of: /posts/1-%EC%95%A1%EC%85%98-%EA%B3%84%EC%82%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0/
---

I picked up Eric Normand’s [*Grokking Simplicity*](https://www.manning.com/books/grokking-simplicity) to learn functional programming. What stuck with me were two more familiar questions: what makes code good, and why are some programs hard to test? The book’s distinction between actions, calculations, and data gave me a way to talk about both.

## Actions

An action depends on when or how often it runs, or it changes something outside the function. A database read can return a different result on the next call; an API request can fail, trigger a change, or charge an account. Even a read with no intended side effect depends on external state.

Actions are unavoidable. The useful design decision is where to put them. A function that calls an action inherits that dependency, making callers harder to test on their own. I try to keep I/O near the edge of the program, pass its results into ordinary functions, and let those functions work with values rather than services.

## Calculations

A calculation returns the same result for the same input and does not change the outside world. Simple addition is one example; factorial is another:

```python
def add(a, b):
    return a + b

def factorial(n):
    # n is a non-negative integer.
    if n == 0:
        return 1
    return n * factorial(n - 1)
```

These functions are easy to test without a clock, a network, or a fixture for a database. Functions such as `map`, `filter`, and `reduce` are useful ways of combining transformations on collections. Their callbacks still need to be free of effects if we want the whole operation to behave like a calculation.

## Data

Data is the information that actions and calculations pass around. Treating a value as immutable means building a new value rather than changing the one another part of the program may still be using.

```python
numbers = [1, 2, 3, 4, 5]
doubled = list(map(lambda n: n * 2, numbers))
```

Here the original list remains unchanged. My takeaway was to make the boundary visible: fetch or save data in an action, transform it in a calculation, and pass the result on as data.
