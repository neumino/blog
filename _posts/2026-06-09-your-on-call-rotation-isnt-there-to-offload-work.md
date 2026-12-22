---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, infra, process, review, ktlo, maintenance, incident]
title: "Hot take: Your on-call rotation isn't there to offload work."
---
{% include JB/setup %}

As projects mature, they inevitably accumulate recurring maintenance tasks. Too often, the easiest solution is: "Just make it the on-call engineer's responsibility." I’ve always considered this as a sloppy approach.

The purpose of on-call is to respond to incidents, outages, and operational emergencies – not to absorb routine KTLO (Keep The Lights On) work.

When repetitive or tedious work gets handed to on-call simply because nobody wants to properly fix them, it’s a sign that

 - The team doesn’t properly own the work
 - They haven’t built the infra needed to automate the work - or make it very easy/mechanical

My last point also holds for code review. If reviewing PR in your code base is difficult and you offload it to your oncall, it just means your code base is crappy. For +90% of the changes, reviewing them should be straightforward because all the important invariants should be enforced by your core infrastructure.

If the work can't be automated yet, at least consider assigning it to a secondary oncall or creating a dedicated operational ownership model.

The TL;DR is that great infra is superior to weak processes

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineering-infra-process-share-7470093610382921730-tCSu/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
