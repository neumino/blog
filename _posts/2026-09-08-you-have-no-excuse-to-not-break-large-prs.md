---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, ai, productivity, smallpr]
title: You have no excuse to not break large PRs
---
{% include JB/setup %}

(I’ve been pretty busy with work, hence the little activity here, but more on this in a later post)

In the past, large PRs were frowned upon from reviewers. My experience has been consistent that writing small PRs allows you to merge all the changes faster than with a single large PR, pre and post AI.

While it's true that you could have an AI review your code (so AI could handle large PRs), some of the issues around large PRs would still persist (e.g. you trigger more tests at pre-merge so are more likely to run into flaky tests – this is just statistics).

Today AI makes it extremely cheap to break down PRs (and manage them!) so there are little to no reasons to not do it. You would end up merging faster because:

 - You have less flaky tests
 - You are less likely to have merge conflicts after your tests are done running
 - You make it easier for a human (including those using AI) to review your code

The productive engineers that I’m working with, still send fairly narrow/targeted PRs - but their volume has significantly increased. Beside the productivity boost, I would also recommend to do it, especially for junior engineers as it forces you to structure your thoughts on how your changes work – this is the most obvious difference between a junior and a senior engineer during  interviews.

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineering-ai-productivity-share-7502838933190332416-G_h_/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
