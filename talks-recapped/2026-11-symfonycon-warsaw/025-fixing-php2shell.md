# Fixing PHP2Shell

> **Talk Abstract**
>
> This talk reflects on the PHP2Shell vulnerability, telling the full story of
> what happened and discussing its impact and why it gained so much attention.
>
> We will cover the whole process, from what led to its discovery to testing and
> validation to remediation and how the PHP team coordinated and rolled out the
> fix.
>
> Discussion will include how agentic security research combined with human
> expertise led researchers to the exploit and how LLMs are changing the landscape
> of security going forward.
>
> We will reflect on lessons learned, share advice for other projects and the
> wider PHP ecosystem, and provide practical suggestions for organizations and
> projects.

Speaker: Volker Dusch (edorian)
* [Slides](https://speakerdeck.com/edorian/fixing-php2shell-symfonycon-warsaw-2026)
* [🐙 github](https://github.com/edorian)
* [🦣 mastodon](https://phpc.social/@edorian)

## Recap

A behind the scenes look: how it was first detected by humans,
why it took so long to fix,
and some fun facts on how edorian got interviewed by the news
and how they ended up reporting the issue.

### Why it took so long

The security issue was first spotted while fixing something else,
but there's a big gap between "there's a possible OOM exploit"
and "we can exploit this using steps A, B, C and D".
When you don't have a proof of exploit and you are under constraints,
things with higher (and proven) priorities get worked on.

![The security issue was first spotted while fixing something, but there's a big gap between "there's a possible OOM exploit" and "we can exploit this using step A, B, C, D". When you don't have a proof of exploit, and you are under constraints, things with higher (and proven) priorities get worked on.](./025-fixing-php2shell/00-gap.jpg "The security issue was first spotted while fixing something, but there's a big gap between \"there's a possible OOM exploit\" and \"we can exploit this using step A, B, C, D\". When you don't have a proof of exploit, and you are under constraints, things with higher (and proven) priorities get worked on.")

*The security issue was first spotted while fixing something, but there's a big gap between "there's a possible OOM exploit" and "we can exploit this using step A, B, C, D". When you don't have a proof of exploit, and you are under constraints, things with higher (and proven) priorities get worked on.*

### PHP matters

PHP2Shell got LOADS of coverage,
yet other languages were having similar issues
(Java2Shell, Node2Shell, Ruby2Shell, etc).
The reason PHP got so much attention is because it matters.
The often quoted "PHP powers 70% of the web" might not be accurate,
but the general idea is still true.

![PHP2SHELL got LOADS of coverage. But other languages were having similar issues (Java2Shell, Node2Shell, Ruby2Shell, etc). The reason PHP got so much attention is because it matters. There's been a lot of "PHP powers 70% of the web" quotes published, and that number might not be accurate, but the general idea is still true](./025-fixing-php2shell/01-coverage.jpg "PHP2SHELL got LOADS of coverage. But other languages were having similar issues (Java2Shell, Node2Shell, Ruby2Shell, etc). The reason PHP got so much attention is because it matters. There's been a lot of \"PHP powers 70% of the web\" quotes published, and that number might not be accurate, but the general idea is still true")

*PHP2SHELL got LOADS of coverage. But other languages were having similar issues (Java2Shell, Node2Shell, Ruby2Shell, etc). The reason PHP got so much attention is because it matters. There's been a lot of "PHP powers 70% of the web" quotes published, and that number might not be accurate, but the general idea is still true*

My main takeaway: PHP matters, it's quite safe and the process is tight.
Making PHP secure means patching vulnerabilities
and following responsible disclosure and release,
and it's great to see the language is in good hands.
But it needs funds to keep going.
