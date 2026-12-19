# FrankenPHP & Worker Mode: is your Symfony application really ready?

> **Talk Abstract**
>
> Switching to Worker Mode with FrankenPHP or Swoole boosts the performance
> of our Symfony applications.
> But watch out, in this new paradigm, PHP is no longer "stateless"!
> A single state mutated in a shared service,
> and you're guaranteed to leak data to your users.
>
> Through this experience report, discover the anatomy of "State Leaks",
> how static analysis works to detect them,
> and how I ended up creating Igor-PHP to audit your projects.

_Originally in French_
Speaker: Kévin Martins (KevinMartinsDev)
* [Video](https://www.youtube.com/watch?v=Z2dJvDs68g4)
* [Talk page](https://afup.org/talks/5668-frankenphp-worker-mode-mon-application-symfony-est-elle-vraiment-prete)
* [IgorPHP](https://github.com/igor-php/igor-php)
* [🐙 github](https://github.com/KevinMartinsDev)

## TL;DR

Kévin explains what to check before running a Symfony application
in FrankenPHP worker mode.

My own strict rules for worker mode were:

* no stateful services in the dependency injection container
* no Doctrine ORM

And my more flexible ones:

* no state in services that grows without limit (for example a memoization
  array), or that only applies to one request
  (for example a user ID or a purchase ID)
* alternatively, implement `ResetInterface`
  so that Symfony clears that state between requests

Kévin showed cases I hadn't thought of:
leaks through variables captured by closures,
and `__destruct()` methods that no longer get called.

To find these, he created IgorPHP, which you can run in CI.
I still need to try it:
the FrankenPHP maintainers recommend it in their documentation,
but I want to see for myself.

He also recommends monitoring after the deployment (for example with Datadog),
and using Ember to check that you have the right number of workers.

## Recap

Kévin has about ten years of experience as a backend developer,
mostly with Symfony and API Platform,
and is lead backend developer at Matawan.
Matawan sells a mobility SaaS: devices in buses, boats and other public
transport (ticket validators, tablets, smartphones) send their data to a
backend that public transport operators use to run their network,
ticketing included.
The backend is built with Symfony and API Platform.

He started with a show of hands:
who had put FrankenPHP in production in classic mode,
who had done it in worker mode, and who slept well since.
Fewer hands went up for the last question.

### Classic mode first

Matawan had heard about FrankenPHP in many conferences,
so they tried it, starting with classic mode.
They already had a Docker image with PHP-FPM and nginx:
switching only meant changing the Docker image, with no code change,
in a day at most, mostly to make sure the PHP configuration was the same
on both sides.

He showed the latency graph of one service during the deployment:
with PHP-FPM, the latency wasn't stable, with peaks up to 700 ms,
and with FrankenPHP the average latency was much lower and stable.
Matawan deploys several versions at the same time (N, N+1, N+2)
and moves the traffic progressively between them,
so the graph needs some care to read,
but the latency was divided by almost three.

### Worker mode on a benchmark

With FrankenPHP, you're promised up to 3.5 times faster responses
in worker mode, which is what got Matawan interested in the first place.

To compare, Kévin used Vegeta, a load testing tool that sends a number of
requests over a given time, on an endpoint listing passengers
with a random filter.
He ran it locally, without any cache, to measure the raw server performance.

| | Classic mode | Worker mode |
| :--- | ---: | ---: |
| Minimum latency | 263 ms | 44 ms |
| Maximum latency | over 3.5 s | 160 ms |
| P95 | 3.4 s | 112 ms |

The minimum latency was divided by 6, and the median by 7.
Kévin thinks that in classic mode, requests piled up waiting for the server,
which explains part of the long latencies,
while in worker mode the server kept up with the load.

### The first bug

With these numbers, Kévin and a colleague convinced their managers
to give them time for the switch, by telling them they'd save money.

They tested the endpoint with Postman:
listing passengers with the `deleted=false` filter returned 100 items,
in a well formed JSON response.
They then flipped the filter to `deleted=true`,
and the total number of items didn't change.

They looked at the FrankenPHP documentation,
and found the explanation there: state persisting between requests.

In classic mode, nginx receives the request and hands it to PHP-FPM,
the Symfony kernel gets loaded, the response gets sent,
and everything is thrown away,
so nothing can persist from one request to the next.

In worker mode, the worker has already loaded Symfony and waits for requests:
the database connection and the services are already instantiated,
so Symfony doesn't rebuild them for each request.

The bug came from a filter (Kévin thinks it was an API Platform one)
that checked whether a query parameter asked for soft deleted items,
and if so, called the entity manager to disable the soft delete filter.
The next request then got the entity manager with the filter still disabled.

To fix it, Kévin used Symfony's `ResetInterface`:
when a service implements it, Symfony calls its `reset()` method between
requests, and Kévin's `reset()` puts the entity manager back
in its original state.

They only found this bug by chance, while testing with Postman:
their Behat tests had always passed.
Kévin realized the same problem could be anywhere else in their code.

### No tool for it

Kévin looked at the tools they already used:

* PHPStan: he searched online, and found no rule for this
* PHP CS Fixer: the code was perfectly formatted, so nothing to report
* Rector: no rule for this either

Kévin concluded that none of their usual tools was designed to check
what stays in memory between requests.

He searched further, and found Phanalist, a static analyzer with a rule about
services in a shared memory model.
He ran it on `src`, and got maybe 10,000 errors,
on DTOs, entities, and every other class,
while only services can cause problems, since they're shared once the kernel
has booted.

They still used it for a while, but maintaining it was tedious:
they had added rules to exclude some folders,
and every time a developer created a new service,
they had to update the list so that Phanalist would check it.

Also, the bug he showed was in a vendor,
an in-house bundle shared between their services,
so Kévin wanted to check vendors as well.

Since no tool met his needs, Kévin told himself that in 2026,
with an LLM at hand, he could build one.

### IgorPHP

Kévin named it after Igor, Doctor Frankenstein's assistant,
as a nod to FrankenPHP.

IgorPHP is a linter written in Go, built for Symfony,
which needs as little manual configuration as possible,
unlike the tool he used before,
and which also checks the services coming from vendors.

It has about ten checks, among them:

* properties of a service modified at runtime, the most dangerous case
* variables captured by closures, which persist with the closure
* `__destruct()` methods: someone from the Symfony community pointed this one
  out to Kévin, PHP calls them at the end of the process,
  and in worker mode the process doesn't end for each request,
  so they might never be called
* PHP superglobals: in worker mode, you should get these values from the
  framework instead

### Igor's lab

The IgorPHP repository has an `examples` folder,
with a Symfony project you can start with Docker:
it runs the same project in classic mode and in worker mode,
side by side.

In the first experiment, a `StatefulService` has a cache array,
with `add` and `getData` methods,
and the controller adds a random value on each request.
In classic mode, refreshing the page shows one value each time.
In worker mode, with the exact same code and nothing in the database,
the values pile up in memory, request after request.

In the second one, a service implements `ResetInterface`,
with two arrays: `clean` and `forgotten`,
and the `reset()` method only empties `clean`.
In worker mode, `forgotten` keeps growing.
With IgorPHP, you can check that `reset()` empties every property the service
modifies, since an incomplete `reset()` leaves the rest of the state behind.

For the third one, while discussing the topic with Gemini, Kévin learned that
any function changing PHP's global state is a problem too:
the controller calls `date_default_timezone_set()` to switch to New York.
In classic mode, that's thrown away at the end of the request.
In worker mode, after refreshing, the time zone is still New York.

In the last one, each click adds five emotes to an array,
with a live memory gauge at the bottom of the page.
In classic mode, the gauge doesn't move.
In worker mode, it keeps climbing until the worker runs out of memory and
crashes.
The next refresh gets an answer again,
but a part of your network failing one request every 15
isn't great either.

More experiments are on the way.

### How IgorPHP works

When Symfony builds its cache, it knows about all the services.
Kévin wrote a small PHP bundle for IgorPHP that listens to that event,
and writes a map of the services:
their name, the path to their file, whether they're shared or not
(a non shared service isn't a problem, since it isn't reused),
and other details for the analysis, such as their arguments.

Kévin could have used `debug:container` instead,
but on a large project it would have quickly taken a lot of time,
while writing the map once takes almost none.
With that list, Kévin only parses the files of services,
and skips DTOs, entities and the rest.

To analyze those files, Kévin uses tree-sitter,
a parsing library that turns the source code (a string of characters)
into an abstract syntax tree (AST),
where each element is identified: variables, operators, and so on.
Kévin then looks for patterns in that tree that can cause bugs.
He could have used `grep`, but with the AST, the analysis is much faster,
and doesn't depend on how the code is formatted.

For each issue, the report shows the file (and whether it's in your project
or in a vendor), the message, the line, and a suggested fix.
At the end, a summary gives the number of services parsed,
in your project and in vendors.
Kévin also made IgorPHP read your `composer.json`,
to skip the services coming from `require-dev` packages.

Kévin designed the output so that an LLM can read it directly.
With an option, you get a markdown report,
and if you connect an LLM, you get for each issue:
whether it's a false positive or not, a possible fix, and its severity.

When you run IgorPHP in GitHub Actions, you get GitHub annotations
highlighting the exact line in the pull request,
without configuring anything.

Kévin also built a plugin for JetBrains IDEs:
it shows the same report as the command line, on the class itself,
and manages the baseline,
where you put issues that aren't problems or that you'll handle later,
with the reason they were ignored.

### Symfony and API Platform

Since Kévin works with Symfony and API Platform,
he scanned the services they load at Matawan,
which led to a few pull requests to both projects.
He reassured the room: both are fairly solid on this.

In Symfony 8.1, Nicolas Grekas added a feature that throws away the kernel
and creates a new one for each request.
The pull request has a benchmark (Kévin didn't remember the numbers):
it's slower than pure worker mode, but still three times faster than without
it, and Kévin sees it as a good first step before full worker mode.

### Is your application ready?

To the question in the title, Kévin answered that your application isn't
ready until you've proven it.

The FrankenPHP maintainers now recommend IgorPHP in their documentation.

At Matawan, worker mode has been in production for three weeks,
since 21 and 22 September.
On the graph he showed, the average latency went down,
on a project with heavy traffic: more than 150,000 requests a day at its peak.

Besides static analysis before deploying,
he strongly recommends monitoring after deploying.
Matawan uses Datadog, which Kévin used to watch memory,
to check whether it grew linearly, which would prove a memory leak.

He also used Ember, a terminal dashboard for Caddy and FrankenPHP,
to watch the FrankenPHP workers in real time.
That's how he noticed he had configured too many workers:
he had set 10, and under load, only the first two received requests,
since they were fast enough to handle them all.
According to Kévin, there's no universal rule for these settings:
you have to try, and they can differ from one application or API to another.

This was Kévin's first conference talk.

### Questions

Someone running PHP on AWS Lambda, with a lot of concurrency,
asked whether IgorPHP could help them.
Kévin designed it for worker mode,
and didn't know that setup well enough to answer.
It also only supports Symfony at the moment,
with pull requests in progress for other frameworks.

Someone asked how the team was involved.
At Matawan, the developers have a meeting on Friday afternoons
to present what they found during the week.
Kévin showed the limits of Phanalist there,
and told everyone he'd rewrite it,
built for how Matawan needed it.
He then shared it on the FrankenPHP channel of the Symfony Slack.
There are now two maintainers,
and about ten people around the world have contributed pull requests.
If IgorPHP misses a case, open an issue, or a pull request:
it's open source.

Someone asked whether Matawan gave him time for it.
He built it mostly on weekends:
he tested it at work on Mondays, wrote down what he found,
and worked on it at home in the evening.

