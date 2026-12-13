---
layout: portfolio-article
title: Reporting a Chromium Time Picker Bug
date: '2021-10-19 13:00:00 +0900'
permalink: /writing/chromium-time-input/
translation_of: /posts/chromium-input-time-issue/
---

I reported an inconsistency between Chromium’s inline time field and its graphical picker. This describes the behavior I observed in 2021, not necessarily what current releases do.

The default step for `<input type="time">` is one minute. With an initial value that included seconds and milliseconds, the inline field showed those components without letting me edit them, but the graphical picker did let me change them. I expected both interfaces to respect the same granularity.

I used a minimal example to compare the default with an explicit one-second step:

```html
<input aria-label="Default step" type="time" value="13:50:02.922">
<input aria-label="One-second step" type="time" value="13:50:02.922" step="1">
```

The important comparison was within the first field: try editing the inline seconds, then open its picker and check those same components. Chromium triage marked the issue **Available**. That was the status I recorded, not confirmation of a fix.
