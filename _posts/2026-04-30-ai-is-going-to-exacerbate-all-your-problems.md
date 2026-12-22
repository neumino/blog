---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, ai, security, scalability, job, layoff]
title: AI is going to exacerbate all your problems
---
{% include JB/setup %}

My hot take on the software engineering industry today is that in the short/mid term, we’ll need more engineers than ever (despite recent layoffs at Meta/Amazon/Oracle/etc.) – the main reason behind that every small issue you postponed is getting worse with AI.

A few examples:

 - If you committed some secrets in some commit messages and didn’t rotate them, AI will find them and use them when it will find that it doesn’t have access to something it needs to complete its task.
 - If you tried to do security through obfuscation, you have already lost against AI
 - If you didn’t build a scalable pre-merge infrastructure, AI will take it to its knees because people (and AI) will increasingly create more changes that need testing

I also believe that you can’t just bury your head in the sand and ignore AI because the external landscape is going to evolve with AI, e.g. you can’t defend against AI powered attack with standard security defenses, your competitors will have an edge with AI etc.

TL;DR is that AI will stress test every part of your infrastructure and that you have to harden all of it (for security, for scalability, for correctness etc.) – yes AI can help fix some of this, but you can’t fully offload it to an agent yet.

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineering-ai-security-share-7455637834511638528-RShP/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
