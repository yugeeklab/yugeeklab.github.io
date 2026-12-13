---
layout: portfolio-article
title: 'Chromium Code Health: Verifying Bounds Checks in a List API Migration'
date: 2021-10-26T07:36:19.834Z
permalink: /writing/chromium-list-bounds-review/
translation_of: /posts/chromium-codehealth-remove-use-of-listvalue-getdictionary/
---

Chromium’s Code Health issues often replace an older API with a newer equivalent. This change involved moving away from the legacy `ListValue` accessors. I initially treated it as a mechanical cleanup, but a reviewer asked whether the replacement still checked the index before using it.

I did not know the answer right away. I traced the list view into Chromium’s `CheckedContiguousRange` and its checked iterator. The implementation and its unit tests established the behavior I was looking for: an invalid access fails a bounds check rather than silently returning a value. The tests explicitly verify that misuse fails fast.

The replacement passed review and was merged. My takeaway was that finding a method with a similar name is only the first step in an API migration. The reviewer needed evidence that the new method preserved the old call site’s contract, including what happens when the caller makes a mistake.
