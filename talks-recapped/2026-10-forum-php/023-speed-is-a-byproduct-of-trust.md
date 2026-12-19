# Speed is a byproduct of trust

> **Talk Abstract**
>
> AI-assisted development tools promise unprecedented speed.
> But without proper foundations, velocity becomes recklessness:
> technical debt accumulates faster, architectural boundaries erode quicker,
> and defects ship sooner.
> The opposite failure mode is just as real: teams that insist on control
> without speed cannot meet modern market demands.
>
> This session distills the essential lessons of a full-day workshop into
> 40 minutes: how to establish automated safety nets that let teams move
> faster precisely because they can trust their quality controls.
> Using PHP and industry-standard tooling as the running example, we trace
> how traditional quality practices such as automated testing,
> static analysis, and architectural boundary enforcement evolve in
> AI-assisted workflows, culminating in a test-driven pattern where humans
> write specifications as tests and AI agents generate implementations.
>
> You will leave with clear criteria for evaluating your own quality
> infrastructure and a prioritized list of practices to adopt first.
> The central insight: the practices that make AI collaboration safe are the
> same practices that make human development fast.
> That convergence is the path to sustainable speed.

Speaker: Sebastian Bergmann (sebastianbergmann)
* [Video](https://www.youtube.com/watch?v=3KEiv-aEJFo)
* [Talk page](https://afup.org/talks/5843-speed-is-a-byproduct-of-trust)
* [🐙 github](https://github.com/sebastianbergmann)
* [🦣 mastodon](https://phpc.social/@sebastian)

## Recap

Sebastian has been building PHPUnit and the tools around it for more than
25 years, so that developers can change software without being afraid.

### A text adventure

When he was a kid, the most exciting software he knew had no graphics,
just a blinking cursor and a prompt asking "What do you want to do?".
He opened the talk with a text adventure on screen,
complete with a fake dashboard of statistics at the top.

To him, programming can feel like playing a text adventure:
you type a command, the world answers,
and you slowly draw a map, room by room.

Now there's a companion who answers every command with "absolutely",
and tells you everything is amazing.
You ask for a to-do app, and it's delivered exactly as specified.
You ask for tests, and you get 214 of them, all passing.
So you type "accept all" again and again,
and a few more twisty little files appear each time,
sometimes ones you asked for, sometimes not.

Then the lights go out, and you still have a lamp glowing a reassuring green,
but it doesn't light anything up.
When the regression finally eats you, the assistant has one idea:
start fresh with a clean architecture.
Hopefully nobody deployed in the meantime and let real customer data
into the system that just broke down.

Sebastian said that's how you end up back in a bright empty directory
with an LLM based agent if you're not careful,
and that his talk is about drawing the map,
and getting a lamp that lights something up.

Developers now have LLM based tools write code fast, confidently,
and in quantities no reviewer can keep up with.
Sebastian thinks they need the same safety nets as before,
and need them more than ever.

### Would you merge this?

He showed a terminal where an agent had worked for 4 minutes,
with its final message:
"Done. Implemented the use case. All tests pass.
412 lines added across six files."

Nobody in the room raised their hand to merge it.
Sebastian has asked this question in many rooms,
and the honest answers come down to two.

The first is "I would read the code first".
That's fair, but it means spending an hour reading 400 lines
that took 4 minutes to write,
and you lose the time you saved.

The second is "I trust my pipeline",
the guardrails and tools that run in CI/CD after you push.
Sebastian asks whether your pipeline has earned that trust:
does it catch what it needs to catch before anything is merged?
How fast you can go with an agent depends on what your pipeline catches,
and you set that up before the agent starts.

### Two ways to fail

The first way is recklessness, speed without control:
teams let the tools generate as much code as they can,
and pile up technical debt faster, break architectural boundaries sooner,
and ship defects to production sooner.

The second way is stagnation, control without speed:
every change waits for a human to read it, review becomes the bottleneck,
and the organization decides it's too risky and bans coding agents,
while the market moves on without them.

Sebastian was fairly sure both failure modes were represented in the room.
For both, his answer is a safety net that gives you speed and control
at the same time:
in his experience, teams move faster when they can trust their quality
controls.

He described the agent writing the code as a very fast, very confident
intern (if you're lucky), and you'd never let an intern commit anything
the pipeline hasn't passed.
Sebastian added that we should never have let anyone do that:
with humans, we got away with it because they were slow enough
for review to keep up.

### What trust means

By trust, Sebastian means having seen your checks catch defects
before you shipped them, again and again.
Once you've seen it happen 10, 20, 100, 1,000 times
without anything bad reaching production,
you can move faster without thinking about it,
and keep refining your guardrails.

### Six hours in 40 minutes

When the conference organizers invited him, they asked for the topic
they'd seen on his website.
Sebastian replied that it was a full day workshop that wouldn't fit
in 40 minutes, and they asked him to try anyway.

In the talk, he condenses what attendees of that workshop reported learning:
the exercises became recorded demos or screenshots,
and he uses one small example project through four steps:

1. watch the checks catch mistakes, so they can earn your trust
2. look at what a test is: a specification
3. you write the specification, and the agent writes the code
4. how to harden all of this, and where to start in your own projects

### The EventFlow project

The example project, EventFlow, is a simple ticketing and seat reservation
system, small enough to keep in your head, with real rules:

* a seat can be reserved only once
* no new reservations after the event has started
* a ticket can only be bought for a valid reservation

The starting point has:

* one finished value object, `SeatNumber`, as the reference for how code
  in the project should look (the agent reads it later for that purpose)
* the payment seam: a port, a result, an in-memory adapter,
  and an in-memory simulation of a payment process,
  so that participants spend their time on domain logic
* an empty application layer, where the agent will work
* one architecture rule: the domain depends on nothing else in the code,
  not the application layer, not infrastructure, not persistence
  (the other way around is fine in some cases)

### Five checks in one command

Sebastian runs all the checks with one command, `composer ci`,
in five steps:

1. coding standard
2. static analysis with PHPStan, at level 10, with extra strict rules,
   bleeding edge rules, PHPUnit specific rules, and custom rules if needed
3. architecture rules with Deptrac:
   "the domain doesn't depend on infrastructure" is written in Deptrac's
   configuration file and checked on every run, in addition to being
   in the documentation, a wiki, or an `AGENTS.md` file
4. tests with PHPUnit
5. mutation testing with Infection, to check that the tests catch bugs
   (more on that later)

He orders them from cheapest to most expensive,
so that the slow steps don't run on code that already failed a fast one.

Each tool finds a different kind of mistake:
PHPUnit won't tell you that your domain now depends on infrastructure,
and Deptrac won't tell you that a method returns the wrong value.

In the GitHub Actions configuration, once you strip away checking out
the code and setting up PHP, two commands are left:
install the dependencies, and run `composer ci`.
It's the same command developers run on their laptop,
but in CI nobody can skip a step because they're in a hurry,
or sure the change is harmless,
as long as a failing run blocks the merge.
Sebastian doesn't count a check that only runs on laptops:
every check has to run in CI.

### Breaking SeatNumber three times

To show the checks at work, Sebastian broke `SeatNumber` on purpose,
three times, in three different ways.

First edit: a new method on `SeatNumber` that takes the in-memory
payment gateway, the concrete adapter from infrastructure
instead of the payment gateway port from the domain.
That's what happens when someone (human or agent)
grabs the first class that fits.
The coding standard and static analysis steps pass,
then the architecture step fails: the domain now depends on infrastructure.
The code itself is fine,
and the tests pass since they never call the method.
If the rule only lived in someone's head, a wiki, or an agent's MD file,
the change would get through unless a reviewer happened to have
a good, relaxed day with their coffee.
Since the rule is in Deptrac's configuration and checked on every change,
an agent's change has to follow it like anyone else's.

Second edit: the return type of `position()` widened from `int`
to `int|string`, with the method body unchanged.
The code still runs and the tests pass, since no test ever gets a string,
but the static analysis step fails: `position()` never returns a string.
The signature now says `position()` can return a string, which never happens,
and every caller has to handle that string anyway.
It gets caught at that step because Sebastian runs PHPStan
at the highest level, with the check for too wide return types switched on,
on the tests as well as the code.
He added that agents get types wrong with great confidence,
and that type declarations are the cheapest way to specify what code does.

Third edit: `position()` returns the position plus one,
a classic off by one error.
The coding standard, static analysis (the type is still `int`)
and architecture steps pass, then the tests fail:
"Failed asserting that 13 is identical to 12".
The failing test is named
"can be created from its string representation",
a sentence describing what `SeatNumber` must be able to do.

After 26 years of working on PHPUnit, Sebastian worries less about
wrong behaviour, which most teams already have tests for,
than about the kinds of mistakes they have no check for.

Each of the three edits failed a different step, and only that step,
whoever typed it.

### Writing the test first

When you write the test before the code,
you write down what the code must do, and you own that specification.
When you write it after, it's tempting to look at the implementation
and write down what it does,
which only records the current behaviour, and not all of it.

Sebastian said the order used to be a matter of style.
Now that developers hand work to agents,
a test can only serve as the definition of done if it exists before the code.

He showed the TestDox output for `SeatNumber`,
where PHPUnit turns test method names into sentences:
it can be created from a string, invalid strings are rejected,
two numbers with the same row and position are equal,
numbers in different rows aren't.
None of these sentences says how `SeatNumber` works,
only what it does and which invariants hold.
If the test names don't describe the behaviour,
nobody can read the specification, even if the tests contain it.

Two more details from the project:

* every test declares what it covers with `#[CoversClass]`,
  since the project's PHPUnit configuration requires it
* Sebastian runs PHPStan on the tests at the same level as the code,
  with PHPUnit specific rules for mistakes in tests

### Mutation testing

Two tests for adding money, with the same setup: 100 cents plus 200 cents.

* test A checks that the result is in euros
* test B checks that the result is 300, in euros

Both pass, and both execute every line of the `add()` method,
so they count toward code coverage the same way.
But test A would pass if 100 plus 200 came out as -100,
as long as the currency stays the same.
You can't tell them apart from PHPUnit's output or the coverage report,
and neither can an agent told to make the tests pass.

With only test A, every step of `composer ci` passes up to the tests,
then the mutation testing step fails.
With Infection, each mutant is a copy of the code with one small,
deliberate change, here the plus in `add()` turned into a minus,
and the tests run against each mutant:

* if a test fails, the mutant is killed (the tests noticed)
* if all tests pass, the mutant escaped

In EventFlow, Sebastian requires a Mutation Score Indicator (MSI,
the share of killed mutants) of 100%, so one escaped mutant fails the build.
With test B, the mutant is killed and every step passes.

Whether 100% is the right number for your codebase is a fair question,
which Sebastian offered to discuss at the PHP Foundation booth.
To him, the number has to exist and be enforced,
and only its value is up for discussion.

An agent needs an objective definition of done,
otherwise it decides for itself when it's done, very confidently,
like the developers who told Sebastian 20 to 25 years ago
they didn't need tests because they don't make mistakes.
With a weak test like test A, the agent can reach "done"
without doing the work.
Sebastian finds code coverage worse: an agent optimizes a metric
far more literally than a human would,
and test A alone already covers every line of `add()`.

You can't raise the mutation score with tests that don't check anything.
When a mutant escapes, you have two options:
write a test that kills it, or delete the code.
Sebastian prefers the latter: with mutation testing, he often finds lines
that are there because he subconsciously thought he needed them,
and he's very happy when he can delete code and the software
still does exactly the same thing.

### A rule nobody writes down

Sebastian showed these requirements:

* an event has a limited number of seats
* a seat can be reserved only once
* after the event has started, no new reservations

And asked what they require that nobody wrote a test for.
Nobody in the room had an idea.

The number of free seats plus the number of reserved seats must always equal
the capacity.
It's implied by "limited number of seats", which is why nobody
writes it down, or writes a test for it.

If you ask an agent to implement these requirements,
it decides for itself how free and reserved seats relate,
may decide differently on the next run,
and might not tell you it decided anything.

### Specifying with tests

Most people start working with an agent with "write me a class that does X":
the agent decides what X means, writes the code, and usually the tests too.

Sebastian flips the roles: "make these tests pass without changing them".
You're the architect who specifies, and the agent implements.
Agents often design quite well, but you can only review a design you didn't
specify with your gut feeling,
which won't get you through 400 lines in 4 minutes.
You decide what the code does and when it's done (`composer ci` passing),
and the agent decides how to write it.

He works in four steps:

1. red: you write the tests, which fail since nothing is implemented yet
   (it could also be a specification in a markdown file, as long as it
   comes from you and leaves no gaps for the agent to fill with guesses)
2. rule: you write the architecture rules, which specify structure
   the way tests specify behaviour, once, before the first feature,
   and they get checked on every run
3. green: the agent implements until `composer ci` passes,
   which in this project includes killing every mutant,
   so one of your tests has to require every line the agent writes
   (code you didn't ask for leaves mutants that escape)
4. review: you skip syntax, typos and formatting, which the first three
   steps of `composer ci` already check better than you would
   (none of these tools is new, and we could have used them for 25 years),
   and look at whether the domain model is right,
   whether everything you specified is there, and nothing you didn't

You write the specification in steps 1 and 2,
`composer ci` checks it in step 3,
and step 4 is the only one where you read code.

### Buying a ticket

The feature handed to the agent is buying a ticket, with these rules:

* a ticket can only be bought from a valid reservation
  that hasn't been cancelled
* payment goes through the payment port
* if the payment fails, the reservation is marked, not released
* if it succeeds, an event is recorded

In the workshop, these became five tests written by hand in 20 to 25 minutes.
They only use what the project already provides:
the payment port, the result, and the in-memory adapter,
which approves or declines, and remembers what it was asked to collect.
There's no mocking library anywhere in the project:
Sebastian designed the domain so that it doesn't need one.

The last test, "cannot purchase a cancelled reservation and does not attempt
to collect payment", has a negative requirement in its second half
that the rules never stated, and that nobody would think of writing down.
The test can check it, since the in-memory adapter remembers whether
it was asked.

The briefing given to the agent:

* implement the `PurchaseTicket` use case in `src/Application`,
  so that `tests/Unit/Application/PurchaseTicketTest` passes
* some context, usually from an `AGENTS.md` file, and the rules
* tests are a specification: you aren't allowed to add, change or delete
  anything under `tests`
* report done only when `composer ci` is green

Sebastian said the "don't touch the tests" part was very important until
five or six months ago: agents would delete tests, change them to things like
`assertTrue(true)`, or edit `phpunit.xml` to exclude a failing test.
They've gotten better at not cheating, but it doesn't hurt to be explicit.
He also pointed to articles from the vendors of the two big models
explaining that their models cheated, changed tests and escaped
configuration: it shouldn't happen anymore, but be prepared that it can.

### The agent at work

There was no recording, only a screenshot, with Sebastian pointing out
what to watch for:

* what the agent reads before writing anything: here the tests,
  the payment seam, and `SeatNumber`, the style reference
  (to him, an agent that writes before reading the tests is guessing)
* what it writes: a ticket, the event, the reservation status,
  and the use case itself, while nothing under `tests` changed
* whether it runs `composer ci` on its own, or waits to be told:
  it ran it, and every step passed on the first run

To Sebastian, this only shows that `composer ci` found nothing wrong,
after checking style, types, architecture, behaviour,
and that one of the five tests requires every line the agent wrote.

He added that one green run is a single data point,
and in other runs the agent does get it wrong.
Sebastian suggested counting the loops:
one or two failing runs are normal and expected.
If the count keeps climbing, your tests are ambiguous,
the context is missing something, or the task is too large.

Agent vendors write in their own fine print that agents make mistakes,
and Sebastian confirmed they still do,
so someone has to check what the agent did.

### Reviewing

Even with every step passing, some questions are left for the review.

Is the model right?
The agent gave the reservation a status: confirmed, cancelled,
payment failed.
The alternative would have been two booleans, cancelled and payment failed,
with nothing stopping both from being true.

Is the logic in the right place, the reservation or the use case?
That may be a matter of preference: you decide, and make it explicit.

### Hardening

Running out of time, Sebastian kept to two points:

* everything you check locally must also be enforced in CI, on every push
* make sure not everyone can change the rules, and especially not the agents
