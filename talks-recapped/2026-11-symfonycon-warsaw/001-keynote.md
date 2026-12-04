# Keynote

Speaker: Fabien Potencier (fabpot)
* [🐙 github](https://github.com/fabpot)
* [🦣 mastodon](https://mastodon.social/@fabpot)
* [💼 my LinkedIn post on the keynote](https://www.linkedin.com/posts/loic-faugeron_symfonycon-activity-7534170770030231552-jtjL)

## Recap

fabpot admits that during the last year,
he has written exactly zero lines of code.
He has generated a ton of code, he just hasn't typed it.

![Fabien on stage next to his title slide: "After 40 years of coding, I wrote 0 lines of code this year", Fabien Potencier, SymfonyCon Warsaw 2026](./001-keynote/00-zero-lines-of-code.jpg "Fabien on stage next to his title slide: \"After 40 years of coding, I wrote 0 lines of code this year\", Fabien Potencier, SymfonyCon Warsaw 2026")

*Fabien on stage next to his title slide: "After 40 years of coding, I wrote 0 lines of code this year", Fabien Potencier, SymfonyCon Warsaw 2026*

### Developers should be artists (obsolete)

13 years ago, the very first SymfonyCon took place right here in Warsaw.
fabpot has been coding for more than 40 years, and he loves writing code:
elegant code, fixing problems, refactoring, removing code.

In 2009 he wrote an article saying developers should be artists,
inspired by Paul Graham's book "Hackers and Painters".
It took Da Vinci 13 years to finish the Mona Lisa,
and back then Symfony was five years old, so: unfinished.
After 20 years, Symfony is still not finished
("so we are kind of slower than Da Vinci").

Writing beautiful code used to be the goal, the thing that brought him joy.
He now thinks that's obsolete.
Zero lines is a bit of a lie,
but it's a very small percentage compared to the code written through agents,
in PHP, Go, C, TypeScript, and even Swift,
a language he would never have touched three years ago.

### More pull requests, but not from more people

This year, the number of merged pull requests in Symfony jumped by 130%,
with a big acceleration in August, September and October.

More contributions from the community? Nope.
It's mostly the work of one developer orchestrating a bunch of agents: Nicolas.
Nicolas no longer writes the code himself,
but deciding what to build and what not to build is still a lot of work.
The number of open issues on symfony/symfony is way down,
since most reported bugs got fixed.

With so many fixes, one patch release per month isn't enough anymore:
the core team now does about two releases per month.
Maybe the new normal, maybe not, it's an experiment.

### Automating releases

That's only possible because releasing is automated.
For a security release in May, it took 17 minutes
to publish five Symfony releases, 284 packages in total.

The release process went through four stages:

1. a three page document with manual steps, a human checking everything
2. PHP scripts for each deterministic step, with a human still checking each one
   (and Packagist and the GitHub API not scaling well back then)
3. one big agent skill describing the whole process,
   reporting back after each step for validation:
   from deterministic to fully non-deterministic, maybe not an improvement
4. today, the best of both:
   an agent orchestrates, deterministic scripts do what doesn't need an agent,
   and enough guardrails that fabpot is not in the loop anymore,
   the agent asks for help when something looks fishy

The same goes for blog posts and CVE announcements.

### The TUI component, written by an agent

![Fabien in front of a slide reading "Terminal UI: the first Symfony component mostly written by an LLM", with a link to github.com/symfony/tui](./001-keynote/01-terminal-ui.jpg "Fabien in front of a slide reading \"Terminal UI: the first Symfony component mostly written by an LLM\", with a link to github.com/symfony/tui")

*Fabien in front of a slide reading "Terminal UI: the first Symfony component mostly written by an LLM", with a link to github.com/symfony/tui*

The TUI component, released in Symfony 8.1, is probably the first component
almost 100% written by an agent.
fabpot started it three years ago, talked about it at many conferences,
but never had the time or energy to finish it.
In February he had a use case: his own coding agent, written in PHP,
which needed a terminal UI. So he did both.
He spent a lot of time on the architecture and read a lot of code,
but not every single line, especially not the tests.

My take: the TUI component has been written with agents, and I'm sad to say
it shows.
It's difficult to learn as a human, especially compared to other components.
PHP TUI required some work to learn, but was much easier in comparison.

### Agents in the cloud

That productivity boost is easier as an individual:
your coding agent runs on your laptop, with your skills,
and has access to everything you have access to (which is also scary).
To scale it to a team, you need to run agents in the cloud,
and suddenly you have to take care of credentials, access, local tooling...

At Upsun, where fabpot is CPTO with a team of 100 engineers,
by orchestrating agents in the cloud with workflows,
they cut the time to merge by a large portion,
and the weekly number of merged pull requests went from 1,000 a year ago
to 4,000.
That's just one metric, but they are doing more thanks to AI,
and they now share it as a product: Upsun Dispatch,
orchestrating work between humans and agents.

### The Fast Track book

From day one, the Symfony Fast Track book was designed to be replayable:
the whole book can be run, checking that tests pass, the syntax is valid,
and comparing screenshots before and after.

So agents can easily prove their changes work.
In June, after two years without updates, fabpot moved the book
from Symfony 6.4 to 8.1 (350 pages, 32 chapters) in about one weekend,
introducing Symfony AI, Symfony UX instead of an SPA, Scheduler instead of Cron,
and PHP attributes for everything.
The agent also read the docs and blog posts from 6.4 to 8.1
to figure out what would be useful in the book.

Translations went from 13 languages in the 5.0 days,
done by about 80 human translators, down to 5,
and back up to 9 in a few days with agents
(keeping human choices like the formal "you" in German
and the informal one in Russian).
Native speakers reviewed the French, German and Spanish versions.

The translation app is now open, but this is the one repository
where fabpot doesn't want LLM contributions:
he can generate translations himself,
what he needs is a human opinion.

### Security: more than one report a day

![Fabien at the lectern, next to the "Security reports" section slide](./001-keynote/02-security-reports-title.jpg "Fabien at the lectern, next to the \"Security reports\" section slide")

*Fabien at the lectern, next to the "Security reports" section slide*

Sorry for all the Symfony, Twig and Symfony UX releases
right before the conference!
Keep your packages up to date, and make sure you can do it smoothly,
because this is only accelerating.

For 20 years, the Symfony team received about five security reports per year.
Nowadays it's more than one every single day.
Not all valid, but they all need to be assessed.

![Fabien on stage in front of a slide reading "5 a year → 1 a day: security reports"](./001-keynote/03-security-reports.jpg "Fabien on stage in front of a slide reading \"5 a year → 1 a day: security reports\"")

*Fabien on stage in front of a slide reading "5 a year → 1 a day: security reports"*

Things changed in May, with Anthropic Mythos:
the Symfony team got reports through Anthropic,
and released fixes for 35 CVEs across Symfony and Twig.
They thought they were done.
Instead, everyone pointed their LLMs at the published fixes
to find more of the same,
or to check whether old CVE fixes were actually correct (not always).

![Fabien pointing at a bar chart titled "93 Symfony CVEs, 29 Twig CVEs in 2026: almost twice the 10 previous years combined". From 2016 to 2025 the bars stay in single digits or low tens per year, then shoot up in 2026](./001-keynote/04-cves-2026.jpg "Fabien pointing at a bar chart titled \"93 Symfony CVEs, 29 Twig CVEs in 2026: almost twice the 10 previous years combined\". From 2016 to 2025 the bars stay in single digits or low tens per year, then shoot up in 2026")

*Fabien pointing at a bar chart titled "93 Symfony CVEs, 29 Twig CVEs in 2026: almost twice the 10 previous years combined". From 2016 to 2025 the bars stay in single digits or low tens per year, then shoot up in 2026*

Lots of reports are duplicates, since everyone uses the same LLMs.
But it also means that someone, somewhere, may be trying to exploit the issue,
so every report is more or less a zero day.

### Back to same day fixes

In the Symfony 1 days, fabpot fixed security issues as soon as he got the email,
once spending a whole night fixing and releasing before giving a keynote.
Over time, as the team coordinated with the many open source projects using Symfony,
that went up to two weeks, then two months.
Now they're going back to same day fixes, without coordinating with anyone:
there's no choice.

### CVE numbers don't scale

To get a CVE number, a human has to check the problem and its severity.
GitHub started issuing them, which was a relief, but not anymore:
the Symfony team requested CVE numbers three months ago and is still waiting.

On top of that, Nicolas noticed that, with Dependabot and Renovate,
updates are apparently 12 weeks behind,
so check your dependencies yourself on a regular basis.

The Symfony team fixed the CVE problem by becoming a CNA,
an authority that can issue CVE numbers for Symfony and Twig.
Nobody else can issue them for those projects anymore,
and they issued 34 CVE numbers with the latest release.

![A slide reading "Nov 17: Symfony is a CNA, Red Hat as Root CNA", showing the Symfony blog post "Symfony is now a CVE Numbering Authority" with a "New CVE Program Partner" banner](./001-keynote/05-symfony-is-a-cna.jpg "A slide reading \"Nov 17: Symfony is a CNA, Red Hat as Root CNA\", showing the Symfony blog post \"Symfony is now a CVE Numbering Authority\" with a \"New CVE Program Partner\" banner")

*A slide reading "Nov 17: Symfony is a CNA, Red Hat as Root CNA", showing the Symfony blog post "Symfony is now a CVE Numbering Authority" with a "New CVE Program Partner" banner*

My take: the number of security reports has exploded EVERYWHERE in 2026,
and CVE authorities and GitHub Advisories can't keep up anymore.
When a critical security issue is found, it should now be considered a zero day,
and needs to be patched immediately.
Make sure your project can deploy those security patches at any time.

### Only LLMs can fight LLMs

The Symfony team handles security issues in a private repository,
with an agent pipeline to find duplicates and false positives.
It started as an experiment on Twig in May:
a skill storing all reports, checking new ones for duplicates.

LLMs are really good at finding
"edge cases of an edge case of an edge case", which can never happen in real
life, or reports like "if someone has access to your machine..." (game over
anyway).
So it's paramount to have a human validating these reports.

To know whether vulnerabilities have been exploited,
fabpot recommends an EDR (Upsun's caught the recent Puppet exploit early),
and for applications, Symfony Audit Log:
an audit trail for Symfony, with anonymization, to help with compliance
(ISO 27001, SOC 2, PCI DSS, etc).

### Fix the design, not the symptoms

The Twig team kept getting reports about implicit `__toString()` calls in the sandbox.
The code had a list of conditions for node types to wrap,
and an LLM is happy to keep adding conditions:
"if your code is crap, an LLM is super happy to do crap".

As the human, fabpot steered toward a generic solution:
a new interface letting each node declare whether it's safe to call
`__toString()`, which custom nodes can implement too.
Once it was implemented for all core nodes, the agent found more issues.

### Be more ambitious

The Twig sandbox as a first-class citizen had been on fabpot's to-do list
for years, with four or five abandoned branches.
With an agent, he iterated for weeks over many approaches,
throwing code away freely and focusing on the problem rather than the
implementation: "That's a game-changer".
A sandbox now wraps an environment,
instead of being a flag on an environment that could be misused.

With agents, you can also try things you know nothing about:
for his son's assignment, fabpot prototyped a suitcase tracker,
with a custom electronic board (designed by the agent, printed in China)
and a 3D printed case on its fifth version.
The agent even raised airline regulations about batteries.

### Grill the agent, not yourself

The hard part is knowing when to stop: the definition of done.

fabpot used to rely on the "grill me" skill, where the agent asks questions
about your plan.
It feels good at first, but the agent is always excited about your project:
"have you thought about adding this?"
After 20 questions you have a huge plan, hard to maintain, with a bad interface,
and you don't need most of it.
Now he does it the other way around: he grills the agent.
"Are you sure this is useful? Can we simplify this part?"

Same with software factories: everyone has built one,
and it's endless, so he stopped.

### Software for one

![Fabien in front of the "Software for one" section slide](./001-keynote/06-software-for-one.jpg "Fabien in front of the \"Software for one\" section slide")

*Fabien in front of the "Software for one" section slide*

fabpot doesn't use Claude Code or Codex: he built his own agent in PHP,
to understand how prompts, caching and compaction work.
For its iOS app, he relied on visuals:
"Show me a diagram, show me mockups", instead of pages of text.

His mistake, more than once, was to make everything generic and open source.
Now he builds software for one, optimized for his own use case.
Example: a receipt scanner app.
An agent checked 80 names for availability
(GitHub, Twitter, trademark, App Store) in under two hours.
The app makes small PDF/A files, tags receipts automatically
(personal or company, taxi or restaurant) and sends them to Paperless in one
click.
The code is public, but he won't accept contributions or add features he doesn't
need.

### Maybe slop is not a problem

![Fabien in front of a slide reading "Maybe slop is not a problem"](./001-keynote/07-maybe-slop-is-not-a-problem.jpg "Fabien in front of a slide reading \"Maybe slop is not a problem\"")

*Fabien in front of a slide reading "Maybe slop is not a problem"*

fabpot's new take: maybe slop is not a problem.
The next models will be able to fix today's architecture problems and bugs,
or just rewrite it from scratch.
He barely reviews the code of his personal apps anymore,
thanks to guardrails: skills, tests, screenshots, videos,
proofs that the work is good enough.
As a developer, he's in charge of the intent and of checking the proofs,
what happens in between matters less.

And the last slide: maybe we need to slow down.
"One more prompt and I'm going to bed", we're all doing it.
