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

edorian is the ecosystem security lead at the PHP Foundation,
release manager for PHP 8.5 and head of engineering at Tideways
(and thanked them for letting him focus on this for two stressful months).

### The vulnerability

PHP2Shell is an engine level vulnerability:
attackers can execute code on servers running PHP,
whatever the application, which is rarely the case.

In one of the attack vectors:

1. a request hits the memory limit during startup
   (lots of request parameters, fake file uploads, etc)
2. the memory is freed, but some global data still points to it
3. the next request served by that worker fills it with attacker data
4. data leaks back (e.g. through the session ID cookie),
   which helps work around address space layout randomization
5. and then it's a matter of writing to the right place in memory
   to execute code

### Why it took so long

In 2024, the German Sovereign Tech Fund paid for an audit of PHP
(through OSTIF, done by Quarkslab), the first one in a long time.

While fixing its findings, someone noticed that the out of memory behaviour
could be a problem, with uninitialized data left over.

But there's a big gap between "there's a possible OOM exploit"
and "we can exploit this using steps A, B, C and D".

Each fix idea had trade-offs and BC breaks,
and when you don't have a proof of exploit and you are under constraints,
things with higher (and proven) priorities get worked on.

![The security issue was first spotted while fixing something, but there's a big gap between "there's a possible OOM exploit" and "we can exploit this using step A, B, C, D". When you don't have a proof of exploit, and you are under constraints, things with higher (and proven) priorities get worked on.](./025-fixing-php2shell/00-gap.jpg "The security issue was first spotted while fixing something, but there's a big gap between \"there's a possible OOM exploit\" and \"we can exploit this using step A, B, C, D\". When you don't have a proof of exploit, and you are under constraints, things with higher (and proven) priorities get worked on.")

*The security issue was first spotted while fixing something, but there's a big gap between "there's a possible OOM exploit" and "we can exploit this using step A, B, C, D". When you don't have a proof of exploit, and you are under constraints, things with higher (and proven) priorities get worked on.*

### How it was found

After the 2025 "slopocalypse" of low quality security reports,
the PHP Foundation created its ecosystem security team,
with a grant from the Linux Foundation's Alpha-Omega, to help secure and support PHP maintainers.

Part of that work was soliciting audits,
for php-src itself and for the long tail of Composer packages.

edorian reached out to OpenAI's Patch the Planet initiative,
and Calif got in touch:

* end of July 2026, Calif started their audit
* 11 August, they called: "we have this finding, it's probably a big one"
* a few days later, they had working exploits
  against default configured Docker containers and other software
* 10 days later, Wiz reached out with other attack vectors
  into the same underlying issue

### The fix

Arnaud Le Blanc, Ilija Tovilo and Jakub Zelenka fixed the C code,
full time for many weeks, funded by the PHP Foundation,
while edorian did the coordination, media and vendor relations.

Because the vulnerability was so deep in the engine, with so many entry points,
the fix touches around 200 files and 10,000 lines (tests included):
missing a single spot after announcing a fix would be the worst case scenario.

* out of memory: PHP now defers to a safe point in the VM and exits the process,
  and above a hard limit (a bit higher than `memory_limit`)
  it hard exits and cleans up, so no leftover memory can be abused
* request state: all request globals are now reset before every request

For the last 3 or 4 weeks, there was a daily one hour call
with Calif, OpenAI and Wiz:
new findings from the models and the people, details of the fixes, who to talk to.

The fixers were in Europe, so the Americans could review the day's work while they slept.

Fun fact: the people using AI to find the bugs didn't use it to talk to each other or make decisions.

edorian went through two months of Slack transcripts:
not a single blob of slop, and no meeting transcripts (to prevent leaks),
just people taking notes and following up.

### Backports and coordination

* CISA and ENISA were informed ahead of time,
  leading to coordinated public warnings on release day
  (advising to isolate exposed applications when patching isn't feasible,
  which led a lot of people to turn their systems off)
* distributions and LTS vendors got the patches in advance through Openwall:
  Remi for Fedora and RHEL, Ondřej for Debian, Ubuntu and Freexian,
  Ubuntu backporting all the way to PHP 5.5 on 14.04 LTS
* you can't hand someone a 10,000 lines patch and say "have fun backporting",
  so after fixing PHP 8.2 to 8.5, the team wrote a smaller fix for backports:
  it bails out earlier (a DoS is an acceptable trade-off),
  but keeps data and servers safe
* the patch ran early on real workloads, thanks to nicolasgrekas from Symfony
  and Barry from Automattic (WordPress.com), to make sure it didn't break anything
* through Wiz, web application firewall vendors got mitigation guidance,
  and provided telemetry on in the wild exploitation attempts

### Release week

The release was built on the Monday, three days before the planned date,
with a plan B in case it had to move.

On Tuesday, someone leaked (wrong) details of the CVE.

With zero exploitation reported by any firewall vendor (Cloudflare to Amazon),
they announced the release for the next day,
so people could be at their computers, rather than cold dropping the patch.

On Wednesday, the patch went out,
and the following days were spent watching for exploitation
and validating "I can still exploit it" reports.

No unplanned follow-up patch was needed.

### Media

Their strategy was to tell their own story, rather than let people make one up.

Nobody had media training, so no live interviews:
background calls with journalists, approving quotes, helping get facts right.

Most journalists wanted a human story, or an AI story,
not the vulnerability itself.

* two exclusives: The Wall Street Journal (who already worked with Calif) and Heise
* over 50 interviews, thousands of articles
* you can't control the headlines: "AI just found a bug that put 70% of
  the world's websites at risk" versus a sober
  "critical flaws allow code injection in PHP"
* most cathartic moment: a UK comedy sketch
  parodying a BBC cybersecurity expert who didn't know what PHP was
* the eerie part: people who worked on the fix
  couldn't use the tram ticket system afterwards, because it runs on PHP
  and had been shut down

### PHP matters

PHP2Shell got LOADS of coverage, yet other languages were having similar issues
(Java2Shell, Node2Shell, Ruby2Shell, etc).

The reason PHP got so much attention is because it matters.

The often quoted "PHP powers 70% of the web" might not be accurate,
but the general idea is still true:
government sites, infrastructure, and successful businesses run on it.

With a name, a website, and the "AI found it" angle on top, journalists had a story.

![PHP2SHELL got LOADS of coverage. But other languages were having similar issues (Java2Shell, Node2Shell, Ruby2Shell, etc). The reason PHP got so much attention is because it matters. There's been a lot of "PHP powers 70% of the web" quotes published, and that number might not be accurate, but the general idea is still true](./025-fixing-php2shell/01-coverage.jpg "PHP2SHELL got LOADS of coverage. But other languages were having similar issues (Java2Shell, Node2Shell, Ruby2Shell, etc). The reason PHP got so much attention is because it matters. There's been a lot of \"PHP powers 70% of the web\" quotes published, and that number might not be accurate, but the general idea is still true")

*PHP2SHELL got LOADS of coverage. But other languages were having similar issues (Java2Shell, Node2Shell, Ruby2Shell, etc). The reason PHP got so much attention is because it matters. There's been a lot of "PHP powers 70% of the web" quotes published, and that number might not be accurate, but the general idea is still true*

The reactions, from the PHP community and other language communities alike,
were overwhelmingly kind and supportive.

### What's different now

* with agentic tools, it takes a lot less effort to find issues at scale,
  but human insight still matters: how you build your harness,
  and how deeply you understand the software
* attackers take a security announcement as a hint to go looking,
  and a patch as a playbook for building an exploit:
  models read diffs a lot faster than humans,
  so giving a few days of notice is no longer as feasible
* it's still easier to find issues than to fix them:
  the patches people send with their reports aren't as good as the reports
* the next big pain point: cross project vulnerabilities,
  where each project says the root cause is in the other one
  (e.g. OpenSSH with musl accepting any password longer than 256 bytes)

After the release, hundreds of reports were filed on GitHub
(did you know that on GitHub Security Advisories, a project is capped at 100 reports a day?),
plus zip files of "another 150 findings".

When you're in the news, everyone turns their models on your project.

In the November release, they fixed 17 CVEs, 5 of them RCEs,
and most of the work was sifting through duplicates,
with the help of TAMIS, a deduplication tool written by Alexandre
(there's a case study on the Alpha-Omega blog).

### Takeaways

For open source projects:

* have a fully automated release process:
  under the stress of a critical issue, you don't want to discover
  the patch didn't make it into the release
* get an audit or a scan proactively: you're the one best placed to tell
  what's real, and a solicited audit with clear terms and no disclosure deadline
  is a lot less painful than a hostile reporter
* have a way to inform your users: see the PHP Foundation's
  "So You Received a Security Report" guide, by Sebastian Bergmann

For organizations:

* patch regularly, not only when it's in the news:
  unattended upgrades, pull updated base images, rebuild your applications
  (no point tracking 700 CVEs a week in a spreadsheet if you can just update)
* stay up to date with your language and framework versions:
  not every fix gets announced
* infrastructure management isn't optional anymore
* even if you rewrite everything (with an LLM or not), you still need to care:
  code written with AI isn't secure by default
* open source is still winning: AI is built on top of it,
  and community audited code is safer than what you build in private
* explain to your business how discovery and defense change with AI
  (and that with great power comes a great power bill)

My main takeaway: PHP matters, it's quite safe and the process is tight.

To make PHP secure, the team patches vulnerabilities
and follows responsible disclosure and release,
and it's great to see the language is in good hands.

But it needs funds to keep going.
