# SymfonyOnline January 2026

* [Schedule](https://live.symfony.com/2026-online-january/schedule)

## Overview

SymfonyOnline January 2026 was a 16-talk conference
covering the state of Symfony as it approaches its 20th anniversary
and prepares for the Symfony 8 release.

I noticed three major themes across the talks.

Most talks were about **performance and observability**.
Antoine Bluchet presented the new JSON Streamer, Object Mapper,
and compile-time code generation,
with which Symfony's serialization gets about as fast as hand-written code.
Paul Dragoonis delivered a dense workshop-style talk on PHP runtime tuning:
OPcache, FPM, FrankenPHP worker mode, Redis with igbinary,
and Grafana dashboards to make it all observable.
Mitchel Vroege showed how to call Rust from PHP via FFI
to accelerate specific hot paths without rewriting the application.
Benjamin Eberlei explained how, with PHP 8.4's native lazy objects,
Doctrine and Symfony will no longer need to generate proxy code,
with measurable startup time savings.

The second theme was **architecture and design**.
Oskar Barcz made a case for pragmatic CQRS in Symfony:
separate command and query buses, but without event sourcing unless you actually need it.
In his Strategic DDD talk, Rob Allen focused on Bounded Contexts,
Ubiquitous Language, and Context Mapping,
as tools to collaborate with the business rather than as code patterns.
Kris Wallsmith shared how Vacatia uses Symfony Messenger at scale:
multiple buses, message chaining, batching, and tracing across asynchronous workflows.

The third theme was **developer experience and tooling**.
Robin Chalas showcased the Console component's new attribute-based syntax,
with which you can write commands as cleanly as controllers.
Sebastian Bergmann clarified when to use test doubles and when to test with real dependencies.
Christopher Hertel demonstrated the Symfony AI components in action:
LLM integration, embeddings, vector stores, and model inference via PHP extensions.
Pauline Vos live-coded a WebSocket raffler with Ratchet,
showing that you don't need complex infrastructure for real-time PHP.
Nils Adermann laid out the security roadmap for Composer and Packagist:
artifact integrity, trusted publishing, and Sigstore attestations.
Anna Filina gave practical advice on surviving Symfony upgrades
by spreading deprecation fixes continuously rather than batching them.
Valentin Rusev dissected the first Git commit
to illustrate Gall's Law: every complex system that works evolved from a simple one.

## My highlights

My favourite talk was Paul Dragoonis's
[From Runtime to Resilience: Scaling PHP](./024-from-runtime-to-resilience-scaling-php.md).
In a single, extremely dense session, Paul covered `php.ini` hardening,
Composer autoloading, Redis with igbinary, FPM tuning, OPcache internals,
FrankenPHP worker mode, and CQRS projections.
He ran it like a workshop, so it felt like a guided deep-dive
you'd want to replay at half speed while replicating the steps locally.
Of all the talks, it's the one I got the most out of.

I also really liked Robin Chalas's
[Rediscover the Console](./011-rediscover-the-console.md).
With the new attribute-based syntax, writing console commands
is finally as nice as writing controllers.

Benjamin Eberlei's
[How native lazy objects will change Doctrine and Symfony forever](./021-how-native-lazy-objects-will-change-doctrine-and-symfony-forever.md)
was another favourite.
Native lazy objects are mostly a framework concern,
so I won't use them much day to day,
but I found it fascinating to learn how they work under the hood.
In a Magento prototype, making every service lazy saved 25-30% of request time,
so I expect Symfony's container to benefit too, even if by less.

I was very impressed by Antoine Bluchet's
[2025: Performance Milestone for the Symfony Ecosystem](./002-2025-performance-milestone-for-the-symfony-ecosystem.md):
with JSON Streamer, Object Mapper, and compile-time code generation,
Symfony's serialization gets about as fast as hand-written code.

The long-time contributors also showed they're still at the top of their game.
In [Testing with(out) dependencies](./008-testing-with-without-dependencies.md),
Sebastian Bergmann explained brilliantly when to use test doubles and when not to.
Fabien Potencier opened the conference with his
[keynote](./001-20-years-of-symfony-whats-next.md),
and Nicolas Grekas closed it with his
[talk on Symfony 8](./030-a-year-of-symfony-hello-symfony-8.md),
both with the kind of clarity and vision
you'd expect from twenty years of leading the project.

I was most surprised by Christopher Hertel's
[Symfony AI in Action](./016-symfony-ai-in-action.md).
Christopher skipped the hype, and focused on what you need
to integrate AI features into everyday projects.
The Symfony AI components are further along than I expected:
LLM integration, embeddings, vector stores,
and even model inference natively in PHP via the ORT extension.

## Overall impression

Everyone was clearly excited about Symfony 8.
Fabien Potencier opened the conference by reflecting on 20 years of Symfony,
and Nicolas Grekas closed it by walking through a year of contributions
leading to the next major release.
I found all 16 talks solid, and wouldn't skip any of them on a rewatch.
