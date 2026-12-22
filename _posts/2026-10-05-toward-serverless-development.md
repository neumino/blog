---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, ai, serverless, environment, remoteexecution]
title: Toward serverless development
---
{% include JB/setup %}

I believe software engineering will move toward serverless dev environments – that will offer “infinite” compute to support AI-powered journeys.

During the first few years of my career, I had my own laptop/workstation for development. Over time, I moved to cloud instances (e.g. cloudtop at Google, devbox/arca at Databricks) because it was easier to manage (someone was updating all the software, hardware failures were invisible for me etc.) and because it was more performant (e.g. faster network).

At Databricks, my beefy machine was previously the bottleneck for my work – either because of CPU contention during parallel build/tests or because of disk storage shortage (because of multiple worktrees or parallel builds).

I believe the right solution is to move toward serverless development environments where the CEJ will be centered around AI sessions – and where the compute is automatically managed.

This isn’t a simple transition – one has to figure out how to bring a distributed file system and remote compute (e.g. with a bazel remote execution cluster), but this is going to be the path for engineers to be able to fully take advantage of AI.

We are at the beginning of this era, but having seen a peak of this “infinite” compute behind AI is quite an amazing experience.

Thoughts? Would you ditch your VM for a serverless environment?

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineering-ai-serverless-share-7512814494285406209-QGPb/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
