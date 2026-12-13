---
layout: portfolio-article
title: 'Chromium Code Health: Updating a String Accessor'
date: 2021-11-29T07:41:09.982Z
permalink: /writing/chromium-string-accessor-cleanup/
translation_of: /posts/chromium/
---

Chromium’s Code Health issues are a straightforward way to start contributing. This patch migrated a call site from the legacy `ListValue::GetString()` accessor to `Value::GetString()`.

It was a small change. The review went smoothly, and the patch was merged.
