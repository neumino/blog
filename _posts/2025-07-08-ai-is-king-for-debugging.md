---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineer, tool, ai, debugging, productivity]
title: AI is king for debugging
---
{% include JB/setup %}

People on the internet love arguing, and software engineers on the internet are no exception – the most recent controversial topic being about AI writing code.

As much as I’ve used and still use AI for coding, one of the use case where AI truly shine for me is for debugging.

Working on Trust and Safety, I tend to write code across the whole company and/or at a low level in a way that impacts the whole company. The end result is that I sometimes have test failures that are time consuming to address because they are end to end tests with multiple components or that I don’t have any insight on the code flow being triggered. This is where AI has been an amazing productivity boost.

Beside the usual “dealing a legacy large code base”, agents have been super useful to root cause test failures where:

 - The error is wrapped in RPC error code and send between services – so it's pretty tricky to track
 - The error is because some tests were providing some data that were not properly following some RFC – the latest example in my case was some invalid certificate

TL;DR is that AI for debugging has proven to be a huge win for me – but more importantly that like any tool, one has to learn not only how to use it but also when to use it. This comes with experience so I would highly recommend you to jump on the train.

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineer-tool-ai-share-7348370119896498177-fmYJ/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
