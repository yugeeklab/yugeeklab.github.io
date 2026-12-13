---
layout: page
title: 'A Simple Pipeline Pattern in Go'
dynamic_title: true
permalink: /writing/go-pipeline-pattern/
translation_of: /posts/golang-%EB%B9%84%EB%8F%99%EA%B8%B0-%ED%8C%A8%ED%84%B4-pipeline-%ED%8C%A8%ED%84%B4/
---

A pipeline connects several stages through channels. Each stage receives a value, applies a function, and hands the result to the next stage. In this example, five stages each add one, so inputs from 0 through 4 become 5 through 9.

```go
package main

import "fmt"

func worker(in <-chan int, transform func(int) int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for value := range in {
			out <- transform(value)
		}
	}()
	return out
}

func run(in <-chan int) <-chan int {
	out := in
	for i := 0; i < 5; i++ {
		out = worker(out, func(value int) int {
			return value + 1
		})
	}
	return out
}

func main() {
	in := make(chan int)
	out := run(in)

	go func() {
		defer close(in)
		for value := 0; value < 5; value++ {
			in <- value
		}
	}()

	for value := range out {
		fmt.Println(value)
	}
}
```

The producer closes the input channel when it is done. Each stage drains its input and closes only its own output. That lets the final loop finish without a separate signal. This English version makes the input and output loops runnable; they were left commented out in the original note.

With unbuffered channels, a slow downstream stage naturally makes upstream sends wait. The example assumes the caller drains the final channel. If a consumer can stop early, add cancellation so a sender cannot remain blocked. See [Go Concurrency Patterns: Pipelines and cancellation](https://go.dev/blog/pipelines) for that case.
