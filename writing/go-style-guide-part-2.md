---
layout: portfolio-article
title: 'Go Style Guide, Part 2: Concision, Maintenance, and Consistency'
date: 2023-06-18T03:20:07.239Z
permalink: /writing/go-style-guide-part-2/
translation_of: /posts/%EB%B2%88%EC%97%AD-go-style-guide-2/
---

These notes adapt the second half of [Google’s Go Style Guide](https://google.github.io/styleguide/go/guide) and continue [Part 1](/writing/go-style-guide/).

## Give important details room to stand out

Remove repetition, unnecessary syntax, and layers that do not help explain the problem. A table-driven test puts inputs and expected outputs side by side, but a complex row can be clearer as a separate test. Familiar idioms help: Go readers recognize `if err := save(); err != nil` as an error path. If code deliberately branches the other way, make the distinction easy to see.

## Write for the person who will change the code

Choose abstractions that explain the problem and make assumptions visible. Avoid unused features, unnecessary coupling, and dependencies on undocumented behavior. Cover the promised behavior with tests that report useful failures. An interface earns its place when it buys flexibility, but it can hide implementation detail from both readers and navigation tools. Document the contract where that matters.

Small syntax differences can hide large behavioral ones. A separate declaration and assignment can clarify whether a value is replaced or an outer variable is shadowed. Name the ideas in a compound condition rather than making the reader hunt for a negation:

```go
isDivisibleBy4 := year%4 == 0
isCentury := year%100 == 0
isDivisibleBy400 := year%400 == 0
isLeapYear := isDivisibleBy4 && (!isCentury || isDivisibleBy400)
```

## Be consistent at the right scope

Match local conventions where the guide leaves a choice open, such as formatting ordinary errors with `%s` or `%v`. Do not spread a documented violation or a bug just because it is nearby.

- Run `gofmt`, including for generated Go code that people need to read.
- Use MixedCaps or mixedCaps, including for constants: `MaxLength` or `maxLength`, not `MAX_LENGTH`.
- Go does not impose a fixed line length. Restructure a hard-to-read expression rather than splitting an indivisible URL to meet a column limit.
- Read names at their call sites. A package qualifier provides context already; it need not reappear inside each exported identifier.
