---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, ai, techdebt, vision, infrastructure]
title: On AI and tech debt
---
{% include JB/setup %}

AI is extremely good at navigating a legacy codebase and building new features on top of it – something engineers used to dread. It’s equally good at getting rid of all that tech debt, provided you guide it properly.

With all things being equal, I think it’s better to get rid of the tech debt, even with AI, for a few reasons:

 - Moving forward, AI will be more correct – in my experience, tech debt tends to live deep in the codebase, where AI may not go during a shallow exploration.
 - AI costs will be lower – because it won’t have to think as much.
 - Your cognitive load will be lower – it’s easier to understand the changes and vet them.
 - You’ll be able to ship your changes much faster – because you’ll have faster code reviews and fewer outages.

The last two points are probably the most important, since for now, the bottleneck is still the human.

The main “issue” with this stance and doing this kind of work is that you’re optimizing for the whole company rather than just yourself. You may not be the one who benefits from cleaning up the codebase. I’ve always thought, however, that if you can spend 10 minutes fixing a bug to prevent someone else from wasting 10 minutes on it, it’s worth spending the time.

This is where having vision and being in a company that values it matter – what about you? How do you think about tech debt in the AI era?

[LinkedIn post](https://www.linkedin.com/posts/tumichel_softwareengineering-ai-techdebt-share-7505003453182803969-7MFg/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
