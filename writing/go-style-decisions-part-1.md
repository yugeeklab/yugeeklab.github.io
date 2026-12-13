---
layout: portfolio-article
title: 'Go Style Decisions, Part 1: Naming'
date: 2023-07-02T09:03:36.101Z
permalink: /writing/go-style-decisions-part-1/
translation_of: /posts/%EB%B2%88%EC%97%AD-go-style-decision/
---

These notes adapt the naming section of [Google’s Go Style Decisions](https://google.github.io/styleguide/go/decisions). The [core style guide](https://google.github.io/styleguide/go/guide) covers formatting and takes precedence. See also [Part 2 on repetition and comments](/writing/go-style-decisions/).

## Packages and underscores

Use short, lowercase package names. Multiple words normally run together, as in `tabwriter`. Underscores are unusual outside conventions such as external `_test` packages, test and example names, generated-code imports, and low-level system bindings. Prefer a name that tells callers what the package does over `util` or `common`. When an imported name collides with a local one, choose a readable alias and apply it consistently.

## Receivers, constants, and initialisms

Give each type’s receiver a consistent short name, usually an abbreviation of its type: `func (w *IndexWriter)` is more informative than `func (self *IndexWriter)`. A constant should describe what the value means. `maxBatchSize` conveys a purpose; `FiveHundred` only repeats a value.

Keep initialisms intact: `sessionID`, `requestURL`, and `parseXML`. Adjacent initialisms can each follow their own casing, as in `xmlAPI`. Conventional spellings such as gRPC and iOS may need their first segment adjusted when the Go name must be exported.

## Getters and local variables

For an ordinary accessor, prefer a noun such as `Count` over `GetCount`. `Get` is appropriate when it is part of the concept, as in HTTP GET. Use a verb such as `Fetch` or `Compute` if an apparently simple accessor would conceal network I/O or substantial work.

Name locals for their role, not their type or source. `users` is usually clearer than `userSlice`; `userCount` and `projectCount` are useful when both exist together. A short `i`, `r`, or `db` may be obvious in a small scope. As that scope grows, give the name enough context to stand on its own.
