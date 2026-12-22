---
layout: post
category : Growing-as-an-engineer
tags : [softwareengineering, sed, shell, tips]
title: Sed delimiters
---
{% include JB/setup %}

I was today's year old when I found out that you can use whatever delimiter you want in a sed command. I always thought you had to use a slash 😅

sed 's/foo/x/g' is basically the same as `sed 's#foo#x#g'` -- and I have spent years escaping slashes in my sed commands 😭

[LinkedIn post](https://www.linkedin.com/posts/tumichel_i-was-todays-year-old-when-i-found-out-that-share-7351544583685586946-DWC0/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAR7xwEBecyVugMG81Ql1jTrMg6xtopAnTU)
