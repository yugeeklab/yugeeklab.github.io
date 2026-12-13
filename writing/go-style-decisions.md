---
layout: page
title: 'Go Style Decisions: Repetition and Comments'
dynamic_title: true
permalink: /writing/go-style-decisions/
translation_of: /posts/%EB%B2%88%EC%97%AD-go-style-decision-2/
---

These are my notes on the repetition, commentary, and examples sections of Google's [Go Style Decisions](https://google.github.io/styleguide/go/decisions). I first published them in Korean in July 2023. Consult Google's original guide for the full recommendations.

## Let context carry part of the name

A package qualifier is already part of what a caller reads. In a package named `invoice`, `invoice.New` usually tells the reader enough; `invoice.NewInvoice` repeats the noun. Inside that package, `Report` can be clearer than `InvoiceReport` when every report is already about invoices. The objective is to make the name easier to read in context, not simply shorter.

The same idea applies to local variables. Prefer a name that describes the value's role. For example, if the surrounding code makes the type obvious, `timeout` is more useful than `timeoutDuration`. When one function works with both the raw input and a parsed value, distinguishing them can be helpful:

```go
limitText := r.FormValue("limit")
limit, err := strconv.Atoi(limitText)
```

The call site also matters when naming results. In `cache.HitCount()`, a named return value such as `hitCount` adds little by itself. Retain result names when they distinguish values that would otherwise be unclear, especially if several results share a type.

## Write comments where readers will use them

- Keep source comments readable in a narrow editor or review pane. A line near 80 columns is a useful guideline, not a reason to break a URL or reformat unrelated code.
- Give top-level exported declarations documentation that starts with the declared name and explains the contract. For example: `// Open reads the index at path and returns a read-only handle.`
- Give complete sentences normal capitalization and punctuation. A brief field annotation can be a phrase where the field name already provides the subject.
- Indent literal snippets in doc comments and preview how the result renders. A paragraph that reads well in the source may be less clear on the package page.

## Show how the package is used

Put a small, runnable usage example in an `example_test.go` file when it would help a caller understand the API. A Go example with expected output can also be checked by `go test`. When a runnable example is impractical, a concise snippet in the docs can still show the call sequence. The [`time.Duration` example](https://pkg.go.dev/time#example-Duration) is a useful reference.

See also [Effective Go: Commentary](https://go.dev/doc/effective_go#commentary) and Google's [documentation conventions](https://google.github.io/styleguide/go/best-practices#documentation-conventions).
