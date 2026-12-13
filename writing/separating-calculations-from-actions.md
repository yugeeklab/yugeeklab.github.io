---
layout: portfolio-article
title: 'Functional Programming: Separating Calculations from Actions'
date: 2023-03-26T14:41:35.939Z
permalink: /writing/separating-calculations-from-actions/
translation_of: /posts/%ED%95%A8%EC%88%98%ED%98%95-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-2-%EC%95%A1%EC%85%98%EC%97%90%EC%84%9C-%EA%B3%84%EC%82%B0-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0/
---

This continues my reading notes on Eric Normand’s [*Grokking Simplicity*](https://www.manning.com/books/grokking-simplicity). Separating calculations from actions makes program behavior easier to test, analyze, and combine.

## Find what the function reads and writes

Extracting a function does not automatically make it a calculation. Here the addition is separate, but still reads two mutable globals and writes a third:

```js
let num1 = 1;
let num2 = 1;
let result = 0;

function doSomething() {
  addNumbers();
  callApi(result);
}

function addNumbers() {
  result = num1 + num2;
}
```

The two reads are implicit inputs. Pass the numbers as arguments to make the inputs explicit. The assignment is an implicit output. Return the value instead, and keep the effect at the call site:

```js
function addNumbers(a, b) {
  return a + b;
}

function doSomething(a, b) {
  const result = addNumbers(a, b);
  callApi(result);
}

doSomething(1, 1);
```

`doSomething` is still an action because it calls an API. `addNumbers` is now a calculation and can be tested without global state or a network call. The procedure is to extract an operation, find its hidden reads and writes, and turn those into parameters and a return value.
