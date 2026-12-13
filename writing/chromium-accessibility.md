---
layout: portfolio-article
title: Keeping Disabled Date and Time Controls Accessible in Chromium
date: '2021-10-05 15:44:00 +0900'
permalink: /writing/chromium-accessibility/
translation_of: /posts/chromium-accessibility-issue/
---

This was the second Chromium issue I fixed. Blink’s date and time controls contain editable fields with spin-button semantics. Disabling a field stopped it accepting input, but the corresponding `aria-disabled` state was missing.

[ARIA](https://www.w3.org/WAI/standards-guidelines/aria/) lets a control expose roles and states to assistive technology. `aria-disabled` describes the state. It does not replace the behavior that prevents input.

I set the ARIA state in `DateTimeFieldElement::SetDisabled()`, so the interactive and accessible states are updated together. Finding the right test was harder than the implementation change. The distinction worth testing was simple: the field should stop accepting input, and assistive technology should be told it is disabled. The patch was merged.
