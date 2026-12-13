---
layout: portfolio-article
title: Improving Datalist Text Matching in Chromium
date: '2021-09-26 15:44:00 +0900'
permalink: /writing/chromium-autocomplete/
translation_of: /posts/chromium-autocomplete-issue/
---

The first Chromium issue I fixed was about the suggestions in an HTML `<datalist>`. The reporter supplied labels such as “Hozelock 10m Mini Auto Reel” and “Hozelock Auto Reel 40m.” Typing “hozelock” showed all four options and “hozelock auto” showed three, but “40m auto reel” and “autoreel” showed none.

![The issue reporter’s datalist example](/assets/img/2021-09-26-chromium-autocomplete-issue/image-20210926154849732.png)

## Finding the implementation

The issue did not point to a file. I searched [Chromium Code Search](https://source.chromium.org/chromium/chromium/src) for `datalist`, focused on C++ results, and found `HTMLInputElement::FilteredDataListOptions()`. A temporary log confirmed that the reported example passed through the method.

## Making the patch

My first approach normalized the label and matched each search term independently. It handled reordered words, but review caught an important regression: an empty query should show every suggestion. The reviewer also pointed me to the existing `WordBreakIterator`. I read its callers and revised the patch to use it instead of implementing word handling from scratch. I added a GoogleTest case based on the reporter’s example. The patch was merged.
