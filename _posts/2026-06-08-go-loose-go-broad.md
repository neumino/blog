---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, growth, ownership, ai]
title: Go loose, go broad
---
{% include JB/setup %}

One of the strongest drivers of growth in my career has been learning to think beyond my team, my service, and my formal responsibilities.

A common example is when you discover a bug, an anti-pattern, or an operational issue because you happened to get bitten by it. Most engineers will fix the local instance of the problem and move on. I've always felt that's leaving value on the table.

If you have enough insight to understand why a problem matters, it's worth asking a second question: where else does this exist? The highest-leverage engineers don't just solve the problem in front of them; they look for ways to eliminate the entire class of problems across the organization.

This is where I sometimes disagree with how companies think about ownership. Many organizations create strong boundaries around teams and codebases. Ownership is important, but it shouldn't come at the expense of improvement.

My view is two-fold.

1. First, your systems should be solid enough to welcome contribution. The infrastructure, testing, deployment processes, and invariants should be strong enough that engineers can safely make changes outside their immediate area. A healthy engineering organization isn't one where everyone stays in their lane; it's one where good changes are easy to make, bad changes are easy to detect, and the path to contributing is clear.

2. Second, when a problem is important, fix it at the largest scope that matters. Don't ask "how do I fix this service?" Ask "how do I fix this for the company?" Sometimes that means changing a shared library. Sometimes it means adding a lint rule, improving documentation, introducing a platform capability, or rolling out a migration. The specific mechanism is less important than the mindset.

I've always believed that some of the highest-return engineering work comes from finding a problem once and making sure nobody else encounters it again. A fix that removes a recurring issue across dozens of teams is often more valuable than a much larger effort that only improves a single service.

What's interesting is that AI is dramatically changing the economics of this approach.

Historically, large companies (e.g. Google), company-wide changes were possible only with sophisticated processes/tools. Today, AI lowers that barrier significantly. Large-scale improvements no longer need to be purely mechanical transformations. They just need to be AI-friendly. If your codebase has clear patterns, strong invariants, and reliable validation, AI can help identify opportunities, generate changes, and accelerate rollouts at a scale that would have been prohibitively expensive a few years ago.

Curious whether some of you have seen a similar shift. Are organizational boundaries still the biggest constraint, or is AI making broad, cross-cutting improvements substantially easier where you work?

[LinkedIn post](https://www.linkedin.com/posts/tumichel_growing-as-an-engineer-go-loose-go-broad-share-7469504450739691521-TwNU/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
