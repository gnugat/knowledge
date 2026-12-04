# The PHP Runtime I Want to See

> **Talk Abstract**
>
> For twenty years PHP has worked the same way: one request, one process, and then
> everything is forgotten.
> That model is why PHP is simple, robust and easy to deploy.
> It is not the problem.
>
> The problem is what it cannot do.
> Nothing can wait, watch, or remember between requests.
> So we built cron jobs, supervisors, TTLs and Redis keys around the runtime to
> make up for one missing capability.
>
> This talk is about adding that capability without giving up the model.
> I've spent the last months adding background workers to FrankenPHP: long-running
> PHP outside of HTTP, publishing data your requests read directly, with no
> serialization, no TTL and no restart.
> Your controllers don't change.
> Your requests still forget everything.
> Something beside them now remembers.
>
> I'll show what that makes possible, what each step really costs, and why the
> runtimes that ask you to rewrite your code will stay niche while this one
> becomes normal.

Speaker: Nicolas Grekas (nicolasgrekas)
* [Slides](https://live.symfony.com/wikipedia/talk)
* [Demo code](https://github.com/nicolas-grekas/frankenphp-background-workers-warsaw2026)
* [Video of a similar talk at API Platform Conference 2026](https://youtu.be/we_VnX18RQw)
* [🐙 github](https://github.com/nicolas-grekas)
* [🦣 mastodon](https://phpc.social/@nicolasgrekas)

## Recap

nicolasgrekas closed the conference with the PHP runtime we ALL want to see.

### One request, one process

PHP got popular on the web with its model of one request, one process,
forgetting everything and starting again:
simple, robust and easy to deploy.

With FrankenPHP, your app stays alive between requests,
but it can only do something when it receives a request.
To build a live chat, notifications, or anything responsive
using Server-Sent Events (SSE), we need to deploy many components.
Does anyone like having supervisord run a consumer?

![To make a live chat, notifications, or anything responsive using Server-Sent Events (SSE), we need to deploy many components. Does anyone like having supervisord to run a consumer?](./040-the-php-runtime-i-want-to-see/00-sse-components.jpg "To make a live chat, notifications, or anything responsive using Server-Sent Events (SSE), we need to deploy many components. Does anyone like having supervisord to run a consumer?")

*To make a live chat, notifications, or anything responsive using Server-Sent Events (SSE), we need to deploy many components. Does anyone like having supervisord to run a consumer?*

### Background workers

nicolasgrekas has opened PRs on FrankenPHP
to add a "background" worker capability,
keeping connections alive without having to rely on HTTP requests.
Instead, the loop for background workers relies on "ticks".

His solution stays in the PHP realm:

* there's no event loop, so you don't need to think in an async way
  and use extra libraries that support async
  (though you can still add an event loop if you want)
* there's no rewrite in Go or Rust, so you don't need to learn a new language,
  ecosystem and potentially programming paradigm
  (and about 42 minutes of compile time)

![Nicolas' solution stays in the PHP realm: there's no event loop, so you don't need to think in an async way, and therefore to use extra libs that support async (though you can still add an event loop if you want). There's no rewrite in Go or Rust, so you don't need to know a new language, ecosystem and potentially programming paradigm (and about 42 minutes of compile time). His solution feels really natural, and is embedded in FrankenPHP so you don't need loads of external components.](./040-the-php-runtime-i-want-to-see/01-php-realm.jpg "Nicolas' solution stays in the PHP realm: there's no event loop, so you don't need to think in an async way, and therefore to use extra libs that support async (though you can still add an event loop if you want). There's no rewrite in Go or Rust, so you don't need to know a new language, ecosystem and potentially programming paradigm (and about 42 minutes of compile time). His solution feels really natural, and is embedded in FrankenPHP so you don't need loads of external components.")

*Nicolas' solution stays in the PHP realm: there's no event loop, so you don't need to think in an async way, and therefore to use extra libs that support async (though you can still add an event loop if you want). There's no rewrite in Go or Rust, so you don't need to know a new language, ecosystem and potentially programming paradigm (and about 42 minutes of compile time). His solution feels really natural, and is embedded in FrankenPHP so you don't need loads of external components.*

### Blazingly fast

* 6,000 requests per second with a p99 of 11 ms
* 5.5 microseconds per task
* that means 110,000 tasks per second

![The background workers are BLAZINGLY fast! 6000 requests per second with a p99 of 11 ms, 5.5 microseconds per task, that means 110000 tasks per second. And of course the best part: you only need one single external component: FrankenPHP](./040-the-php-runtime-i-want-to-see/02-benchmark.jpg "The background workers are BLAZINGLY fast! 6000 requests per second with a p99 of 11 ms, 5.5 microseconds per task, that means 110000 tasks per second. And of course the best part: you only need one single external component: FrankenPHP")

*The background workers are BLAZINGLY fast! 6000 requests per second with a p99 of 11 ms, 5.5 microseconds per task, that means 110000 tasks per second. And of course the best part: you only need one single external component: FrankenPHP*

But mostly, with background workers, you can watch, wait and remember
without any external components (like a Mercure hub, Redis, etc).
It feels really natural,
and you only need one single external component: FrankenPHP.
