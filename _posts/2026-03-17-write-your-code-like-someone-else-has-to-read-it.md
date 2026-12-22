---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, review, storytelling, readablecode]
title: Write your code like someone else has to read it
---
{% include JB/setup %}

One of my first PRs at Google as an “artisanal” +3k line change. That was a terrible PR and I honestly still feel bad for my TL who had to review it.

There are three reasons you would write a huge PR like I initially did:

 - You never reviewed code, so have no idea what makes a PR easy to review
 - You don’t have enough experience to break down a large change into multiple small parts
 - You think it’s faster because you run pre-merge tests once

For this post, I’ll just talk about how to improve on #1: If you want to learn how to write easy to review PR, you have to review code.

This is an even more important skill today to develop because of AI:

 - AI is going to generate code, so your ability to generate good code is dependent on your ability to review it and guide AI
 - AI has no issue generate large PRs at once
 - If you blindly trust AI, you don’t bring more value than any non-tech person with the same tool

The simplest way to get started is to look at PRs in flight or ask your TL to redirect some PRs such that you can do a first pass. Spend the time reviewing code but more importantly reflect on the issues you see and how you should avoid doing them with your own code.

You will develop many skills but the most important one will be to build a narrative for your change (e.g. is it a no-op, is it the first step before something else etc.).

The side benefit is that once in a while you will see nuggets[1]. What’s the most interesting piece of code you reviewed? 🤣

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineering-review-storytelling-share-7439605863465701376-Jk9V/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
