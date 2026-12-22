---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, outage, aws, postmortem, lesson]
title: Lessons from outages
---
{% include JB/setup %}

AWS us-east-1 went down today – in case you didn't get paged 😅

What's more interesting if you manage a large scale system is to try to learn lessons from this event as they are rare. You can just move one once things recovered but

 - It's interesting to understand if you had cascading failures, e.g. did you overload a shard/replica because that region was down?
 - Did you recover as fast and/or as efficiently once the AWS outage was mitigated? Or did your system struggle to catch up/clear up a backlog of events? Or was something stuck that required manual interventions (e.g. did you run into thread starvation?)
 - Was your system still available for your internal employees and/or your users? If not, should it have?

As much as I think many companies tend to have a too heavy post mortem process, I think drafting one for this event might be interesting and worthwhile

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineering-outage-aws-share-7386059070467682304--B6t/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
