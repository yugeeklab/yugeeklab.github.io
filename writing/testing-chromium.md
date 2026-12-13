---
layout: portfolio-article
title: Writing Tests for Chromium Changes
date: '2021-09-19 23:11:00 +0900'
permalink: /writing/testing-chromium/
translation_of: /posts/chromium-test/
---

By the time I wrote this I had fixed three Chromium issues, each with a test. These are notes from my 2021 checkout; use the official documentation for current tooling.

## Where to start

Add or update a test when a patch changes behavior. I searched Chromium for the function I was changing, found tests for related behavior, and read earlier patches. Starting from a neighboring test was usually easier than starting from scratch. When the right coverage was unclear, I asked the reviewer.

## Unit tests

I built Blink’s [GoogleTest](https://google.github.io/googletest/primer.html) suite and filtered it to the cases I wanted:

```sh
autoninja -C out/Default blink_unittests
out/Default/blink_unittests --gtest_filter='Foo*'
```

## Blink web tests

I built the web-test target and ran the driver against my local build:

```sh
autoninja -C out/Default blink_tests
third_party/blink/tools/run_web_tests.py -t Default
```

In one review I moved an older JavaScript test from `js-test.js` to `testharness.js`. The latter offers `test()` for synchronous checks, `async_test()` for callbacks, and `promise_test()` for promises.

```js
test(() => assert_equals(String(true), 'true'), 'Convert a boolean');
async_test(t => {
  setTimeout(t.step_func_done(() => assert_true(true)), 0);
}, 'Complete a callback');
promise_test(async () => {
  const value = await Promise.resolve(true);
  assert_true(value);
}, 'Resolve a promise');
```

Use the comparison that matches the behavior: reference tests compare rendered HTML; pixel tests compare screenshots; layout, text, and markup tests compare their respective dumps; audio tests compare WAV output. Rendering baselines can vary by platform. The [guide to writing Blink web tests](https://source.chromium.org/chromium/chromium/src/+/main:docs/testing/writing_web_tests.md) covers each format.
