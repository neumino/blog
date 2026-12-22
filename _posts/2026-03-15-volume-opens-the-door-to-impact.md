---
layout: post
category : Growing-as-an-engineer
tags : [softwarengineering, volume, impact, codemachine]
title: Volume opens the door to impact
---
{% include JB/setup %}

I’ve been asked to give internal talks about productivity at Databrick so while I’m noodling on what I’ll talk about there, you’ll get bit and pieces of some thoughts

The naive assumption is that the larger your volume of PRs, the more impact you have. While it’s partially true, I think the most important parts of churning a lot of code are:

 - You have visibility into systemic issues and/or issues at scale – e.g. if the CI/CD infrastructure is 1% flaky, and people merge 5 PRs a week, nobody will notice the flakiness, raise concerns or fix the issue. This means that you have the opportunity to get an impact that others don’t.
 - Similarly to above, you have more visibility into the whole codebase – this means that you are in a better position to understand what frameworks are missing and how you can uplift the whole company through missing infra, shared code or core frameworks.
 - You build trust – your volume likely comes from following up with nits from reviewers, fixing minor bugs that nobody spent time fixing (but wasted a lot of time on) etc. One practical outcome is that you get faster review but that you can also drive large effort without the need of getting managers/roadmap/tickets involved – your local network of trusted engineers allow you to move faster

Many of these points can be expanded further but that’s for another day.

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwarengineering-volume-impact-share-7438696442061348864-jK9V/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
