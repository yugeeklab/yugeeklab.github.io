---
layout: portfolio-article
title: 'Investigating Chromium’s List Marker Spacing'
date: 2021-11-29T07:20:59.171Z
permalink: /writing/chromium-list-marker-spacing/
translation_of: /posts/chromium-fix-a-bug-that-marker-pseudo-element-is-adding-extra-margin-right/
---

I picked up a Chromium issue about the extra space after a list marker. It looked like a small CSS rendering fix. The change itself was small; verifying it across platforms was the hard part.

## What the issue looked like

With `list-style-position: inside`, Chromium allocated more space after the marker than the report expected. The resulting text did not line up the same way as in Firefox. The difference is subtle in the before-and-after captures:

![Chromium rendering before the spacing change](/assets/img/uploads/chromium-margin-before.jpg)

![Chromium rendering after the spacing change](/assets/img/uploads/chromium-margin-after.jpg)

See [the original Chromium issue](https://bugs.chromium.org/p/chromium/issues/detail?id=1241974) for the comparison.

## Why I stopped

Changing the spacing affected many rendering baselines, even on Linux alone. The patch also needed Windows and macOS verification. I had access to Windows but not a Mac at the time, so I closed out my attempt rather than claiming I could verify the change on all three systems. I did not ship the fix.

It taught me to check which platforms a rendering change will affect before estimating it from the size of the diff.
