---
layout: portfolio-article
title: 'Go Style Guide, Part 1: Clarity and Simplicity'
date: 2023-06-04T07:24:06.590Z
permalink: /writing/go-style-guide/
translation_of: /posts/%EB%B2%88%EC%97%AD-go-style-guide/
---

These notes adapt the opening sections of [Google’s Go Style Guide](https://google.github.io/styleguide/go/guide). The guide puts clarity and simplicity first, followed by concision, maintainability, and consistency.

## Make both the purpose and the rationale clear

A reader needs to know what the code does and why it does it that way. Start with names and structure: rename a vague value, separate distinct steps, or extract a cohesive operation. A useful function name can do more than a paragraph of comments.

Explain the reason when a constraint would not be obvious. A closure may depend on how a value was captured, or a permission check may distinguish a caller from the user they represent. Use a comment to record why an apparently simpler solution would break a requirement, rather than to narrate the next line. Public APIs benefit from documentation and runnable examples when callers need to use them in a particular way. For example, the [`sort` package examples](https://pkg.go.dev/sort#pkg-examples) double as tests, and [`strings.Cut`](https://pkg.go.dev/strings#Cut) provides both parts and a found flag directly at the call site.

## Choose the smallest design that serves the reader

Prefer code that reads in execution order and makes values, decisions, errors, and test failures easy to follow. A library may reasonably absorb some complexity to keep common calls simple. Conversely, an explicit step in the caller can be less surprising than a new abstraction. If a measured performance need justifies reusing a buffer throughout a goroutine’s lifetime, document the reason and test the expectations that callers rely on.

Try language features first: a loop, struct, slice, map, or channel may already express the idea. Then look at the standard library and dependencies already in use. A `map[string]bool` may be enough for a membership check. If a test needs to change a configured value, setting it directly is simpler than simulating command-line parsing; exercise the flags or a subprocess when the command-line interface is what needs testing.
