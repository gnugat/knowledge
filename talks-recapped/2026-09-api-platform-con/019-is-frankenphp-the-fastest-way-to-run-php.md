# Is FrankenPHP the Fastest Way to Run PHP?

> **Talk Abstract**
>
> This session takes a closer look at FrankenPHP and compares it with
> established setups such as PHP-FPM, Apache, and Swoole.
> Benjamin will walk through both classic and worker mode,
> compare and contrast their behavior,
> and share insights from benchmarks as well as real production use cases.

Speaker: Benjamin Eberlei (beberlei)
* [Video](https://www.youtube.com/watch?v=3tQ7o4jjAtE)
* [🐙 github](https://github.com/beberlei)
* [🦣 mastodon](https://phpc.social/@beberlei)

## Recap

Benjamin (beberlei) starts by explaining that most of the numbers in his talk come from Tideways,
the profiler he founded.

Sometimes they are aggregated across the whole customer base,
sometimes they come from individual cases.

### Experiment 1: benchmarking FPM vs FrankenPHP classic mode

FrankenPHP's classic mode works just like PHP-FPM,
with PHP's shared nothing architecture fully in place:
when a request starts, the runtime boots and memory is allocated,
and when it ends, everything is cleaned up. Over and over again.

In the first benchmarks, generating HTML, beberlei got pretty much the same results for both:
same requests per second, same response times.

Then he got some weird results: when outputting a binary PDF, there was suddenly a big difference,
and with random binary data of the same size, the results flipped around.

That's because with such a benchmark, you don't only test PHP, you also test the web server stack.

When the PHP side does little work, most of the work is done by the web server.

Apache and Nginx used to behave similarly, but Caddy was built with very different assumptions,
for example about compressed data,
so you need to be very careful to configure them the same way.

On a simple hello world that doesn't rely on encoding, compression or binary formats,
both were extremely fast.

These benchmarks were run under low load (8 concurrent users) on purpose:
under heavy load, you start benchmarking Linux features (scheduling, etc)
rather than PHP.

### Tail latencies

Under load, beberlei saw a problem with **tail latencies** in FrankenPHP:
usually fast, but a select number of requests suddenly super slow.

This matters for high load systems: with 1,000 requests per second,
10 requests every second are above the 99th percentile,
so the risk of hitting an outlier becomes much higher.

Tideways reported this back to the FrankenPHP team,
who have already shipped fixes and improvements.

### It's the same PHP runtime after all

When you benchmark simple synthetic cases, you mostly test the HTTP servers,
so it's hard to attribute any performance difference to PHP.

It doesn't make sense for two shared nothing implementations to be orders of magnitude apart:
startup, shutdown and memory cleanup are the same, and both use OPcache.

If anything, FrankenPHP classic should be a little bit slower,
because it runs with Zend Thread Safety (ZTS) enabled, while PHP-FPM doesn't.

beberlei's conclusion: **don't choose between FPM and FrankenPHP classic for performance**,
just switching won't make your application faster.

It is more about the features and what you want operationally from your runtime.
The FrankenPHP team is more experimental and keeps trying new things,
which is great if you like living on the edge.

Tideways is more cautious, mainly because of the dependency on Caddy:
it is a completely new operational tool,
while they have decades of experience with Nginx and FPM.

### Experiment 2: classic mode in production

Next, they switched one of their dedicated production instances (for a hosting company)
to FrankenPHP classic mode.

It receives a very steady 2,500 API requests per minute of uniform monitoring data:
like a synthetic benchmark, but with production data.

With FrankenPHP, performance turned out worse than with FPM.

It's tricky to compare performance right around a release, as things are a bit wobbly at first.

When comparing 6 hours before with 6 hours after, the numbers got closer,
but tail latencies remained: higher spikes, while performance was similar the rest of the time.

They didn't investigate much further, and there is a caveat:
that instance runs security agents that inspect all syscalls,
and how that impacts performance isn't clear.

beberlei speculates about one difference between FPM and a Go based system:
Go has a garbage collector, which might kick in during a PHP request.

In high performance systems, people usually avoid automatic garbage collection for this very reason,
but he defers to the FrankenPHP team for the details.

Either way, FPM and FrankenPHP classic should converge to the same performance:
web server handling is just a blip compared to a 100ms or 500ms response.

### Worker mode: where the gains are

It gets more interesting with **worker mode**,
where multiple requests run in the same PHP process,
and you decide how much resources get reused across requests.

But how ready is your application for this?
There's a risk factor involved, which we'll come back to.

### Is PHP even the bottleneck?

Across Tideways' customers (over a thousand), split by framework,
**PHP code execution is always a big chunk of the request time**.
It's not true that I/O is always the bottleneck, so there's room for improvement.

Symfony is already extremely optimized (compiled container and config),
while Magento sits at the other extreme, redoing most of its bootstrapping on every request.

With worker mode, you can save the time spent in PHP on:

* **autoloading**: after the first request, classes are already in memory
* **compiling**: not really a factor with a properly configured OPcache,
  apart from a tiny bit of work to wire classes with inheritance into the request's object model
* **service instantiation**: kernel, central services, event listeners, etc
* **bootstrapping**: reading configuration, loading modules and plugins, etc

This block takes a fairly fixed amount of time, so it's usually not the cause of outliers.

But with worker mode, you can't improve: controller code, templating, HTTP lifecycle,
business logic, encoding and decoding, etc.

That code takes the same time on the same runtime.

Note that around 10% of PHP projects have their OPcache configured too small,
which drastically increases autoloading and compiling times
(those projects were excluded from these metrics).

Some numbers:

* **autoloading** is around 5% of the request time for every PHP application
  (a bit less with Symfony), not counting the construction of the instances
* **object creation**: 10% of the time in a Magento example (so 15% with autoloading),
  versus 4% in a Symfony example thanks to its compiled container

So roughly 10% of the time could be saved.

### Experiment 3: worker mode in production

For Tideways' FrankenPHP customers, I/O does take a bigger share,
since a lot of the PHP bootstrapping is gone,
but with only around two dozen of them, the numbers aren't statistically meaningful.

So they moved the same production instance to worker mode,
and saw a massive improvement: average response time down to 35ms,
with the time spent in PHP reduced quite massively.

Compared to FPM, response time roughly halved:
for example FPM spent 6ms in autoloading, versus none in worker mode.

The surprise: **I/O time also went down**.

Theirs is a historic Symfony application that doesn't use the Runtime component,
which is what resets services between requests to reduce risk.

So they ran FrankenPHP in full risk mode,
and the services connecting to Redis and to their queue system
reused their open connections across requests.

Persistent connections through PHP's persistent resource flag tend to cause problems,
so people usually avoid them.

With worker mode, you can reuse connections,
saving not only PHP time but I/O time as well.

### Three levels of risk

How much you get out of worker mode depends on how much risk you're willing to take:

1. **Reset the kernel on every request** (possible with the Symfony integration):
   saves autoloading and a bit of compiling, but the whole object graph is rebuilt every time.
   Lowest risk, as no service can leak data from a previous request.
   Global state (eg static variables) can still leak across requests though.
2. **Reuse the kernel, reset services** implementing the resettable interface,
   which the Symfony integration calls on every request.
   You need to know all the places where state is reused:
   the older and bigger the application, the less likely you do,
   making migrations harder. For new applications it's less of a risk,
   for example with PHPStan rules forbidding static access.
3. **Reset nothing**: what Tideways did. They reviewed the code of just 4 API endpoints,
   handling 99% of the load, and kept routing the rest of the application to PHP-FPM.
   That way, they could reuse both state and open connections,
   with all the problems and benefits that entails.

### Why Tideways stays on FPM (for now)

Despite the results, Tideways isn't moving to FrankenPHP yet:

* operational concerns: they'd have to run both side by side, and have no Caddy experience
* their API is called by machines in a fire and forget fashion,
  so faster responses don't make a big difference
* on their main instance, the same endpoint takes 20ms (versus 200ms on the dedicated one),
  with 1ms of autoloading and 1ms of service creation: not much left to save

If your high volume endpoints are already below 20 to 50ms,
the gains from worker mode might not be worth the change.

### What about Swoole?

beberlei didn't have time to benchmark Swoole, but shared his take:
for him, Swoole is a dialect of PHP, which changes the semantics of the runtime.

You can go further than FrankenPHP worker mode, with asynchronous I/O,
so in theory it's even faster for specific use cases,
but it requires writing very specific Swoole code,
similar to how HHVM / HipHop was a dialect of PHP.

With FrankenPHP, PHP's APIs, runtime and semantics stay the same:
an application that doesn't use global state runs without any changes.
So yes, with FrankenPHP, you can run PHP much faster than before.

### Benefits for FPM too

FPM users also benefit, to some degree, from the work done on the engine for FrankenPHP.

Most notably, an initiative to unify thread safe (ZTS) and non thread safe (NTS) PHP:
FPM scales across processes and runs NTS, while FrankenPHP scales across threads and runs ZTS.

In PHP 5, supporting both was a lot of work for extension authors.
In PHP 7, it got simpler, but ZTS remained a bit slower.
With so many FrankenPHP production environments running ZTS,
it now makes sense to optimize it, and the overhead might become unnoticeable.
The PHP maintainers could then ship PHP in thread safe mode only,
something beberlei has been wishing for for 10 years.

The `parallel` extension would especially benefit from that:
in his very opinionated view, that's the PHP way of writing asynchronous code,
as by running PHP across multiple threads, you can both do parallel I/O (eg multiple database queries)
and work on the results in parallel.
It might not scale like the Node.js approach,
but that's not something 80% of PHP users need.
