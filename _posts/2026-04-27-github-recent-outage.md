---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, correctness, corruption, incident, outage, api, invariant]
title: GitHub recent outage
---
{% include JB/setup %}

A recent GitHub outage[1] may have flown under your radar, not because it wasn’t serious – but because it wasn’t downtime. No red dashboards, no “GitHub is down” tweets, just something far more subtle: correctness issues.

Some of your changes might have been silently reverted without your knowledge.

Correctness issues are some of the hardest incidents to deal with – they are closer to security/privacy than outages:

 - There are no stack traces, no obvious failure signals
 - Systems are still running, just incorrectly
 - It’s hard to pinpoint the root cause – yet you have to figure out how to contain the issue

Detecting these issues are hard, the only signals you get are often weak – having strong invariants is the only right prevention. Tests may help, but these are often not enough because the issues might be race conditions or happening only in rare edge cases.

You must be able to alert if a core invariant is broken even if it’s just once a day – this is the type of invariants I built back in my time at Google. We had SEV0 pages if we were serving targeted ads for a kid even just once.

Building these invariants are often deprioritized because their impacts are unclear – they may not even help you to scale up QPS, but it’s your job as a senior ICs to figure out how to build them all while maintaining/evolving your systems.

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineering-correctness-corruption-share-7454205629482733568-GNk3/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
