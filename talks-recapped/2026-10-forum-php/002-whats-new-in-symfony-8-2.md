# What's new in Symfony 8.2

> **Talk Abstract**
>
> For years, what limited Symfony was never the ideas, nor the contributors.
> It was review time.
> A backlog of around 300 pull requests was simply the normal state of the
> project: good work, written by committed people, waiting for months until a
> maintainer had the hours needed to read it seriously.
>
> That backlog is now around 15.
>
> Symfony 8.2 is the first version released after this shift, and it shows.
> It's the densest release in years, not because someone started writing more
> code, but because the queue finally emptied: ideas that had been waiting for
> a long time all landed in the same version.
>
> This talk goes through what came out of it, from parallel message
> consumption to PGP encrypted emails, including import maps you can actually
> trust.
> It also covers how the review process changed, what the latest generation of
> LLMs brought to it (and what they didn't), and what it means for the next
> versions.

_Originally in French_
Speaker: Nicolas Grekas (nicolas-grekas)
* [Video](https://www.youtube.com/watch?v=8TO9DyJhCzU)
* [Talk page](https://afup.org/talks/5856-les-nouveautes-de-symfony-8-2)
* [🐙 github](https://github.com/nicolas-grekas)
* [🦋 bluesky](https://bsky.app/profile/nicolasgrekas.bsky.social)
* [🦣 mastodon](https://phpc.social/@nicolasgrekas)

## Recap

nicolas-grekas started by saying the last few months were unlike any other
in Symfony's history, and probably will stay unique.

### The numbers

He showed the number of open pull requests at the end of each month.
Through 2024 and 2025, his job was to keep it around 300:
making sure the flow of incoming pull requests didn't outpace
the flow of decisions.

Then in August 2026, something happened,
and the cruising rate is now around 40 open pull requests
(20 at the time of the talk).
There are even more incoming pull requests than before,
but decisions are made a lot faster too.

Over the summer, the number of merged pull requests tripled,
most of the extra ones merged by nicolas-grekas,
because he now works with agents.

On the security side, security@symfony.com
(which also covers Twig, Symfony UX and Symfony AI)
received 219 vulnerability reports,
a completely different scale from previous years.
People scan every codebase with LLMs,
and Symfony is very visible, so it attracts scanners.

The team had to formalize fast processes,
and define clearly what a vulnerability is, compared to a hardening.
If an issue starts with "if someone can write this into the database",
the problem is that they have access to the database:
the rest isn't a security issue.
But once someone gets through that first door,
the team still likes to close the boulevard behind it.

That's 76 hardening improvements, released in the latest 6.4, 7.4 and 8.1.
Exceptionally, 5.4 (normally security fixes only) will get them too,
because LLMs keep hammering on applications,
so if you still run a 5.4 app, get ready to run `composer update`.

On top of that, 12 real security advisories are pending, and stuck:
CVE identifiers are requested from GitHub,
which is allowed 4,000 a month and is saturated.
For over a month, nicolas-grekas has been asking GitHub for CVEs
every three days, with no answer.
Symfony is applying to become a CNA (an organization allowed to assign its own
CVEs), but that will take three months too.
They'll likely publish the advisories without CVEs, and add them later.

As for features: releases used to have a bit under 200 each,
and Symfony 8.2 has 375.

### Review was the bottleneck

The problem that got solved is review.

Even a quick review gets intellectually saturating when there are 300 of them:
it takes courage to open a list of 300 things to do
and say "let's pick one and get on with it".
Getting into a pull request isn't easy,
and two years later, you wonder why that one has been waiting for two years.
That's just how it is, we're human.

### nicolas-grekas's shortlist

His own shortlist, which might differ from yours:
maybe you're waiting for a small line in the changelog
that isn't a headliner.

**Serialized name per group**:
a pull request opened in 2019, with 63 reactions,
to give a property a different name depending on the serialization group
(e.g. `address1` in the registration group, `address2` in another).
A small missing thing, but long awaited
(he doesn't remember who contributed it, maybe an agent).

**Sudo mode**:
an issue from Ryan Weaver, from around 2019 as well.
GitHub asks for your second authentication factor again
before touchy actions in admin areas,
and doing it in a Symfony application was never simple.
It's now native, with a new `is_granted()` attribute,
`IS_AUTHENTICATED_RECENTLY`, true or false depending on
when the user last logged in
(a remember me cookie doesn't count as a recent authentication).

There's also `IS_AUTHENTICATED_VERY_RECENTLY`, for an extra criterion
you implement yourself, for example a bank requiring a hardware key
or a fingerprint in the last 15 minutes.
Only two levels, because that's usually enough
(and it matches the RFCs and standards on the topic):
no need to annoy users with 50 different ways to authenticate.

**OpenID Connect**:
core team members like Florent Morselli (who did WebAuthn integrations)
and Mathieu, experts in security, contributed native OpenID Connect support.
Social login (log in with Google, Facebook, etc) gets a lot easier,
and it's integrated with sudo mode:
when an authentication isn't recent enough,
you can ask the OpenID provider to show the login or 2FA form again,
before coming back to the application.

**Key Management component (KMS)**:
an abstraction to talk to key management systems
(HashiCorp Vault, Azure, AWS, Google Cloud),
to properly encrypt data in your database,
with a master key that is never in your application:
you talk to the server holding it, which generates derived keys,
and then comes the whole machinery of who encrypts, who signs, how to verify.

It's complex, but nicolas-grekas feels agents bring confidence there,
because they know security issues.
After merging a first implementation, the team ran crossfire audits on it.
In one of them, they found that the encryption didn't prevent row swaps:
with database access, you could copy another user's encrypted data
into your own row, injecting fake data without breaking the encryption.
That's now fixed.
There's also a local implementation, for development.

### Messenger

Messenger got a lot of improvements,
some of them coming from a mini drama that lasted an evening.

Ecotone is a library built on top of Messenger like concepts,
adding workflow management with tasks and chained business processes.
Its author wrote an article comparing Ecotone and Messenger
(to say Ecotone is better, of course).
nicolas-grekas gave the article to an agent,
asking it to list the features missing from Symfony.
It found some, not all, and Ecotone is still a great library,
but some of what's now in Symfony comes from that.

**Concurrency**:
`messenger:consume async --concurrency 8` starts one worker
that manages 8 processes internally, with a single connection to the backend:
the main process connects to AMQP, fetches the messages,
dispatches them to the 8 children, and sends acknowledgements back.

You could already start 8 workers in parallel,
but people running thousands of workers need fewer connections
to their AMQP server to handle the load.
Jonathan Wage, a long time Symfony and Doctrine contributor,
pushed for this one.

**Fetch size**:
historically, Messenger handles messages one at a time.
With fetch size, the consumer asks the backend for, say, 10 at once.
With a concurrency of 8, fetching them one by one would be a shame.
Both are independent, and nothing changes by default.

**Batch dispatcher**:
sending 1,000 messages means 1,000 round trips to the backend.
With the batch dispatcher, you pass a bus, dispatch several messages,
and get several envelopes back.
Handlers and middlewares work exactly the same:
with a stamp, the transport is told to put the message in a pool,
and everything gets flushed in one round trip
before the dispatch function returns.
Some behaviours differ (e.g. you don't get each message's queue ID),
but insertion speed improves by several orders of magnitude,
depending on the backend.

**Outbox**:
messages are first stored with Doctrine in the database,
then a worker forwards them to AMQP.
The message is part of the same Doctrine transaction as everything else:
if the transaction fails, the message never reaches the queue,
and if it's committed, the message ends up in AMQP.

**Claim check**:
for big messages (e.g. carrying documents, not that he recommends it),
the payload gets stored in another backend (a PSR-6 cache),
on the local filesystem or something shared.
The message in the queue only says where to fetch the payload,
which gets reconstituted on the other end,
so queues carry smaller messages and handlers still get the real ones.

**Signing**:
in 7.4, signing messages by type was added
(e.g. making sure it was really you who sent a `RunCommandMessage`).
It was buggy: LLMs found ways around the signatures, now fixed.
You can now also sign per transport: everything written to it or read from it
is signed, so there's no need to check the message type first,
and signatures get verified a lot earlier in the process.

**Message chains**:
a new stamp, with a helper, creates an envelope describing a chain of messages:
dispatch `ChargeCard`, and once another worker has handled it,
automatically dispatch `ShipOrder` with the order ID.
The `ChargeCard` handler doesn't need to know about the next step.

If `ChargeCard` fails, the usual retry cycle applies,
and if a retry works, the chain carries on.

Usually, a message that keeps failing ends up in the failure queue,
to be fished out later.
As an opt in alternative, a chain can dispatch another message on failure
(e.g. `CancelOrder`), bypassing the failure queue:
the catch of a try/catch, staying in the world of handlers.
The failure handler receives the error context (an error details stamp, etc),
so it knows which step failed, and can roll back what was processed.

### Random picks

**Secret rotation**:
lots of things in Symfony derive from the kernel secret (`APP_SECRET`),
used to sign URLs, remember me cookies, login links, Messenger messages.
What if someone leaves your team with the secret?
They can still forge remember me cookies, sign URLs, create login links.
He asked the audience who handles this: hardly anyone.
So if he visits you and takes a picture of the secret,
he's good for 10 years.

You can now define several secrets:
all of them are used to verify signatures,
and the first one is used to sign new payloads.

**Subcommands**:
like `docker compose` or `git stash pop`,
console commands can now use spaces instead of colons
(`cache clear` rather than `cache:clear`).
More interesting: options can be attached to each level,
so `bin/console docker` handles a context,
then `compose` handles its own set of options, and so on.
It's just parsing the command line a bit differently,
but it's more modern and expressive, and it works with autocompletion.

**Recording HTTP calls**:
merged the day before the talk, after a long time maturing:
add the `#[UseRecord]` attribute to a PHPUnit test to record real HTTP traffic,
and replay it on following runs, depending on the `SYMFONY_HTTP_RECORDER`
environment variable.
Mocking APIs gets a lot easier
(see the [Beyond Mocks](../2026-11-symfonycon-warsaw/007-beyond-mocks.md) recap
for more details).

**Forms as attributes**:
define a DTO, add `#[AsForm]` on the class and `#[FormField]` on properties,
with the options you need, and that's your form.

**Workflows as classes**:
instead of describing a workflow (places, transitions, etc) in YAML,
create your own class (e.g. `OrderWorkflow`) with attributes on it.
The best part: you can add your own business methods,
rather than relying only on the generic, somewhat obscure,
`WorkflowInterface`.

**Mailer**:

* provider templates: render an email using a template stored at the provider,
  passing the variables, through a new remote template abstraction
* tracking: click and open tracking settings are now abstracted,
  with a global config option to disable everything by default
  (the CNIL rapped companies tracking without consent this summer),
  and per email overrides based on user preferences

**FrameworkBundle split**:
Until now, code got added endlessly to FrameworkBundle:
its configuration tree is a real forest,
and components are tangled (if there's a cache and forms and the validator,
do something different, etc).
nicolas-grekas had agents reorganize it, with two goals:
untangle that bowl of noodles, and get rid of the `framework:` prefix
in front of every Symfony configuration (which he finds annoying).

Each component now has its own bundle (HttpClientBundle, RoutingBundle, etc):
about thirty new bundles, which you don't register yourself.
When you register FrameworkBundle, it registers them all, each handling its own part,
and as a bonus, the `framework` level can be dropped.
There's no BC break, both work, and the old way isn't deprecated:
it's cosmetic, so forcing everyone to change would be a shame.
Recipes will be updated to drop the `framework` level.

**Listener ordering**:
instead of a priority number, you can say a listener runs
before or after another one (e.g. before the router listener):
declaring the order rather than a number is a lot more flexible.

**Methods as services**:
put the `#[AsCallable]` attribute on methods to turn each of them
into a service: a closure you can inject and call.
Handy for a class with variants
(export to CSV, export to XML, etc, as in the pull request).

**Removing services when a dependency is missing**:
mostly for bundle authors:
Symfony had lots of code like "if forms aren't there, remove everything
related to forms", meaning compiler passes, logic, and bugs.
Now a tag declares it, such as removing a service if the `profiler` service
is missing.
That's code removed from Symfony, and probably from your bundles too,
and things get more declarative.

**Performance**:
he had an agent analyze performance in prod and dev,
at compile time and at runtime:
he wants prod faster, but also a smoother development experience.
They found plenty: the container should compile less often and faster,
and the toolbar should show up a bit earlier,
since some work can now happen after it's displayed.
He thinks it will be one of the fastest Symfony versions.

**Error page**:
the issue with the most reactions on the repository:
a redesigned error page.
Everyone knows the old one, so it'll take some getting used to:
it changed, but the errors stay the same.

**Integrations**:

* about thirty bundles, as mentioned
* Key Management comes with 8 bridge packages
* 5 new Notifier bridges
* new Mailer bridges for more providers
* new Messenger transports, including one based on AMPHP connectors
  (Redis, databases, etc), working with fibers:
  Fabien contributed it to use Messenger in his own asynchronous project,
  so that queues keep running while the UI refreshes

### How the review process changed

On a personal note: his son was born on 19 June,
and he spent July fully with him.
When he got back to work in August,
he knew he couldn't work the same way:
the baby is often in his arms, and everything felt different.

He had been using agents since late 2025, early 2026,
but he didn't deliver any faster,
because he used them to babysit everyone a bit.

In August, he launched an agent, asked it to read the logs of everything
they did over the last months, and turned that into skills.
With those skills, he got confident enough to run agents in parallel.

Reviewing a pull request in Symfony isn't accepting an issue
and its description.
Tell an agent to handle an issue and it takes it at face value.
So in the skills, he tells the agents to challenge everything:
the reporter may be talking nonsense,
but there might still be something worth digging into.

That's how he absorbed a big chunk of the backlog very quickly:
out of the 300 waiting pull requests, 55 just needed a go or a minor tweak,
but got forgotten while others took priority.
The agent screens them, checks the tests, rebases,
and then they go through it together.
Nothing got merged without him looking carefully,
but it goes a lot faster.

At some point, the agent started closing pull requests
because their issue had been closed.
The issue had been closed by Carsonbot:
"nobody said anything for 6 months, closing".
Robots talking to each other.
So the skill now says: "candidates and evidence, never decisions".
Don't take anything at face value, and reappropriate every subject.
Instead of confidently saying anything, the agent challenges everything.

Hours of review turned into: the agents do the first review,
handle everything obvious, and then they decide together.
He asks questions ("did you check this angle?"),
and the discussion happens at the design and architecture level,
rather than details, which gives him confidence in what he merges.

One example: someone helping on HttpClient reported a crash every
50,000 requests.
There were three issues and three pull requests to fix it,
but behind them were two bugs that none of the descriptions or fixes covered.
The agent had to dig, with his help:
"it works like this?", "no, that's not credible",
until it found the actual cause.
It takes time, but he could never have explored that alone,
unless he multiplied himself 50 times.

On tests: tests using reflection, or mocks, end up testing themselves.
Put in your skills that a test reading a private property
to check that it changed is worthless, and goes to the bin.
The only valuable tests use the public API.

Some traps he ran into:

* he gives the agent a lot of latitude on his laptop,
  like looking at neighbouring repositories
* git worktrees hardlink the project, `vendor` directory included,
  and `composer update` modified files in place, keeping their inode:
  all worktrees got the new version, while one runs Symfony 6.4
  and another 8.2, so he sent a patch to Composer to create new inodes
  when writing files
* the agent rebooted his machine a few times,
  forgetting to set memory limits

On writing style, the agent started saying
"sorry, it's been two years since we got back to you".
Open source maintainers say thank you, not sorry.
Generated replies also went from around 2,000 characters to 300,
after he told it to stop writing walls of text,
and to learn from how he wrote in 2025.

In the end, he's still the one who decides and challenges:
humans are still the only ones who know what's worth investigating,
and worth solving.
He believes that's where the cohabitation happens,
in Symfony, and in your projects too.
