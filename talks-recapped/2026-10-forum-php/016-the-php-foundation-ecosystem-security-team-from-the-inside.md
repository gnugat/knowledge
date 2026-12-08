# The PHP Foundation's Ecosystem Security Team from the inside

> **Talk Abstract**
>
> PHP runs a huge part of the web: Symfony, Laravel, WordPress, Magento...
> and the tens of thousands of packages you pull from Packagist without even
> thinking about it.
> Yet the security of this ecosystem has never really been anyone's job.
> And since LLMs learned to dig up vulnerabilities in bulk, the stakes have
> changed scale: the same tool that helps defenders also arms attackers.
>
> To answer this problem, the PHP Foundation created a dedicated team:
> the Ecosystem Security Team.
> Our mission fits in three words: identify, prioritize, inform.
> All of that before it becomes your problem in production.
>
> Let's go behind the scenes: the tools we use at the foundation, how the
> projects we work on are chosen, what we actually find there, what we fix,
> and where humans remain irreplaceable behind the machine... For now.

_Originally in French_
Speaker: Alexandre Daubois (alexandre-daubois)
* [Video](https://www.youtube.com/watch?v=UQDZT-RMyxU)
* [Talk page](https://afup.org/talks/5729-l-ecosystem-security-team-de-la-php-foundation-de-l-interieur)
* [🐙 github](https://github.com/alexandre-daubois)
* [🦋 bluesky](https://bsky.app/profile/alexdaubois.bsky.social)

## Recap

alexandre-daubois is CTO at Les-Tilleuls.coop,
a security engineer at the PHP Foundation,
and a maintainer of Symfony and FrankenPHP.

He opened the talk with a screen full of email notifications:
security reports, all sent by people who want to help.
And that, he said, is the whole problem.

### The Internet Bug Bounty shuts down

Since 2012, the Internet Bug Bounty paid security researchers
for findings in open source projects such as curl, Node.js and PHP.
Over 14 years, it paid out 1.5 million dollars:
80% for discoveries, 20% for remediation
(the people fixing the issues got paid too).

Community projects like PHP, before the PHP Foundation existed,
had no way to pay the people handling their vulnerabilities,
so programmes like this one kept the ecosystem a bit safer.

The money went to whoever found a valid issue.
With LLMs, finding issues became free and infinite:

* in January 2026, curl left the programme, overwhelmed by reports
* in March 2026, Google stopped accepting AI generated reports through it
* on 3 April 2026, the Internet Bug Bounty was suspended

It took four months, from the moment LLMs and agents became mainstream,
for the "immune system" of open source to saturate and shut down.

The weapons of defense are also the weapons of attack:
LLMs find real vulnerabilities, but they also produce lookalikes,
and someone has to read every single report.

### Nobody's job, nobody's paid

Symfony, Laravel, WordPress, Magento,
and tens of thousands of packages run in your production,
maintained by people you don't know and that nobody pays.

Symfony and FrankenPHP have core teams,
but plenty of projects have a single maintainer.
For example, Lexbor, the URL parser used inside the PHP interpreter,
is maintained by one person, while PHP runs about 75% of the web.

When that person receives security report after security report,
they start thinking they wrote a sieve, that they're putting everyone at risk.
alexandre-daubois has seen many maintainers burn out over the last months
and walk away for that reason.

### The Ecosystem Security Team

In May 2026, the PHP Foundation announced the Ecosystem Security Team:
securing the whole PHP ecosystem, not only the interpreter,
finally became someone's full time job.

The team is funded by Alpha-Omega, a Linux Foundation initiative
through which sponsors give money to open source projects to secure them.
Among its sponsors are Anthropic, OpenAI, GitHub, Google, AWS and Microsoft,
with 12.5 million dollars to distribute.

alexandre-daubois pointed out the odd duality:
the companies paying for the defense are the ones who opened the floodgates.

The team is led by Volker Dusch (edorian),
with help from Sebastian Bergmann, one more person, and alexandre-daubois.
Their goal is to prioritize, identify and inform (maybe even fix),
across the whole ecosystem, before LLMs become far too powerful
and it turns into a massacre.

### Scrutineer

The team has an inbox where maintainers can ask for a scan of their library.
Since the team had access to models not yet available to the public,
the requests piled up.

They needed something faster than them, that doesn't get things wrong too often:
they didn't want to become the people spamming maintainers with LLM reports
and leaving them to sort it out.

Alpha-Omega started [Scrutineer](https://github.com/alpha-omega-security/scrutineer),
a harness written in Go and driven by LLMs, to automate and industrialize
scans of public repositories.
It's built for operators, and for all of open source, not only PHP.

When the team launches a scan with it, the findings go through these steps:

1. scan
2. verification: the LLM checks its own finding,
   to make sure it's potentially a true positive
3. triage: a human accepts or rejects the finding
4. draft of the security report
5. final structured report, sent to the maintainer

For the scan, they use a big skill called security-deep-dive:
hundreds of lines explaining to the LLM how to properly scan a repository.
The skill has to output JSON, validated against a JSON schema:
if the output doesn't match, the LLM is told to generate it again.
That's how they get structured findings (ID, title, severity, confidence, CWE, etc)
out of a verbose LLM, with plain old JSON schemas.

For each finding, the LLM follows six steps,
and can stop at any of them:

1. trace the input
2. cross the trust boundary
3. write and run a reproducer
4. look for precedents of this bug class
5. prove reachability
6. score the severity

About trust boundaries: writing a malicious PHP script that does
something malicious isn't a vulnerability of the PHP interpreter.
Every project needs to define where its trust boundary is.

About reproducers: in the report schema, an executed one is mandatory.
If you send a security report without a working proof of concept,
it gets closed right away.
Hundreds of the emails PHP receives say
"theoretically it could break, but I haven't tested it".

His advice, if you do security research: scanning means executing.
Make sure of what you send, and don't waste people's time.

### Scanning safely

When you scan repositories, you also have to protect yourself:

* sandboxing is mandatory: throwaway Docker containers,
  deleted at the end of the scan
* sources mounted read-only, so the LLM doesn't get ideas
* a network allowlist, since you don't know what the repository will run,
  or where it will send data
* the `CLAUDE.md` file is deleted before any scan,
  since it could contain malicious instructions, for example to exfiltrate
  your private SSH keys
* a Dockerfile per language, to install the right tools
  (a PHP interpreter for PHP projects)

The per language profiles were a request from edorian,
which alexandre-daubois developed with Alpha-Omega.

There have been plenty of cases in security history where the security
people got compromised themselves, which then led to supply chain attacks.

There was no live demo, on purpose: imagine scanning Symfony on stage
and getting 20 findings displayed in front of everyone.

### Choosing what to scan

First come the maintainers who asked for a scan:
they made the effort, so they go first.
When the initiative was announced, with Claude Mythos access,
plenty of them reached out.

Then, plainly, the most downloaded packages on Packagist:
the top 300, starting with Symfony, Laravel and the likes.

In the first month alone:

* 300 packages scanned, about 10 a day
* 35 maintainers contacted by the team, with structured reports they trusted
* more than 100 fixes deployed

There's a lot of noise in the scans:
many findings aren't vulnerabilities but hardenings,
things that aren't a security issue but are still worth fixing.

### It doesn't only happen to others

One day, alexandre-daubois scanned API Platform,
and with Scrutineer he found a CWE-843 (type confusion):
the code declares type A, but you can inject type B.

This happens a lot in PHP, a weakly typed language,
when type declarations are missing.

The code relies on an invariant, something considered 100% true
(for example "this array always has at least one element"),
but in reality the array is sometimes empty, which breaks the invariant
and can lead to a security issue.

Declaring a vulnerability is a real responsibility:
you request a CVE, it gets published in vulnerability databases worldwide,
and Linux distributions update their packages to protect their users.
Hardenings don't go through all of that.

This one was a true positive, of low severity,
and an advisory got published for API Platform:
Antoine Bluchet, lead maintainer of API Platform, accepted the report,
GitHub issued CVE-2026-5464, and two humans checked and validated it.

### Where the human stays

The question is how far you can trust the machine.

Trust gets earned: at first, people checked every command the LLM ran,
now it commits and pushes, with auto mode, and nobody looks anymore.

For the triage step, though, the human isn't going anywhere.
Reports often turn out to be:

* already fixed two years ago, in a more recent branch the reporter didn't scan
* only reachable in debug mode
* only working on full moon nights
* outside the threat model, so not crossing the trust boundary

alexandre-daubois often disagrees with the LLM's conclusion on a report,
especially about the threat model.

In PHP's `SECURITY.md`, the team documents the threat model and trust boundaries:
PHP doesn't do sandboxing, yet plenty of reports assume it does.
PHP recently added an `AGENTS.md` and a `CLAUDE.md` to the interpreter,
since everyone does security research with LLMs and LLMs read those files.
They list what isn't accepted as a vulnerability, such as:

* using FFI
* running malicious code designed to corrupt memory
* passing malicious arguments to functions not meant to receive them
* `unserialize()` on untrusted input

Among security folks, the joke goes:
confidentiality breach, of course it's security,
integrity breach, of course it's security,
availability (denial of service), meh.

But it is security: if you can deterministically crash the PHP process,
for example with FrankenPHP, you take down the whole FrankenPHP server,
and if you can do it forever, the site stays down.
For PHP, that's a vulnerability.

In FrankenPHP's own security model, the maintainers state for example that
reports concerning the PHP interpreter belong to the interpreter, not FrankenPHP.

With documents like these, LLMs have what they need to dismiss findings
outside the model, and in Scrutineer they're taken into account
to avoid false positives: without them, an LLM finds vulnerabilities everywhere.

Then there's the sycophancy problem.
Ask an LLM "are you sure this is a vulnerability?" and it says it isn't,
ask "are you sure it isn't?" and it says it is.
Without a human steering it, the LLM just agrees with you.

### Precedent

When the security team says "this isn't a vulnerability",
they're not just archiving an email: they're setting a precedent.

The next time the same report comes in,
it will be dismissed based on that decision,
and a wrong call could stay in place for 10, 15, 20 years.

So you need to really understand what's going on before deciding:
identifying is automatable (that's why the Internet Bug Bounty closed),
deciding isn't yet.

### Security engineer for the interpreter

On 14 July 2026, alexandre-daubois took a second role:
security engineer at the PHP Foundation, securing the interpreter itself.

The process for each report:

1. a private GitHub Security Advisory comes in
   (private reporting is enabled on php-src)
2. a private fork is created to discuss and review a patch, with tests
3. the severity gets scored: is the attack vector physical, over the network,
   does it require user interaction, etc
4. a CVE gets requested
5. weeks of discussion on the fix pull requests
6. sometimes, coordination with privileged partners
   (Symfony did this with WordPress and Drupal):
   "we're releasing a fix for this issue on that day"
7. simultaneous releases, or simply the monthly PHP security release

The coordination step gets skipped more and more:
with so many reports, fixes have to ship fast, since anyone can find the issue.

Claude or ChatGPT can help understand a report,
or how the 30 year old engine works,
but if something goes wrong, alexandre-daubois is the one responsible,
not Claude.

### What the reports look like

100% of what PHP receives is AI generated:
since at least January 2026, not a single report out of hundreds
was written by a human.

* duplicates by the dozen: someone blogged about an issue,
  which was classified as not a vulnerability,
  but every LLM found it, and it got reported dozens of times
* bursts of 5 to 10 reports from the same person within 10 minutes
  (maybe the best researcher in the world, but that's not his theory)
* huge reports: he showed the shape of a single advisory,
  so long it took two slides

The team started adding rules to the repository to tell LLMs to tone it down:
reports would explain that the issue impacts WordPress,
with its 130,000 downloads a day, when all the team wants to know is
what the problem is, and where.

In all that mess, one in a million is real.
It's rare, but it's why they read everything else:
missing one could be dramatic.

### Things calmed down a bit

For the Ecosystem Security Team, things calmed down:
the maintainers who wanted an automated scan reached out a while ago.

At the foundation, alexandre-daubois is the only one whose mission is reading
reports, but four or five other foundation employees also work on security,
and he couldn't do it alone.

Yet with every new model release, they see a new surge of reports.
Anthropic and others started adding guardrails to make their models harder
to use for this kind of task.
They're sometimes too strict, even annoying,
but they protect the people trying to keep up.

Sending an LLM finding takes 5 minutes,
reviewing it, understanding it and taking responsibility for it
can take 1 or 2 hours: the imbalance is total.

### Takeaways

* report vulnerabilities properly, with a reproducer you actually ran
* enable private vulnerability reporting on your GitHub repositories:
  it's free, one button, and your users will know which door to knock on
* sponsor the PHP Foundation, so the language stays secure,
  with people reading the reports

Six months after the Internet Bug Bounty stopped,
the number of reports keeps accelerating.
They could stop, but the PHP security team doesn't have that luxury:
for each well meaning person sending an LLM report,
there are likely more scanning for vulnerabilities to exploit.
So they keep reading, until maybe one day it can be automated.
