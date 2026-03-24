# Building Native Apps with PHP

> **Talk Abstract**
>
> I'll show how we're building native mobile apps with PHP and go deeper into how it works

Speaker: Simon Hamp
* [Video](https://www.youtube.com/watch?v=ojy6LtaoRdI)

## Recap

Simon Hamp demonstrates NativePHP live, and pitches it: it's a project he has
been building with his co-founder Shane.

Simon makes an unusual claim, so he takes the time to explain it:
the PHP is compiled natively for iOS and Android, and runs directly on the device.
It doesn't render HTML inside a mobile shell, and it isn't transpiled into
something else.

### PHP as a glue language, taken to mobile

Simon's explanation of why PHP is well-suited to this is worth repeating.

In most systems, we don't use PHP to handle HTTP directly (we have web servers
for that), or to store data (we have databases for that):
we use PHP as the glue between those systems.
PHP is a layer on top of C, more memory-safe and approachable, sitting in the
middle of everything.
Simon argues that it can play the same role on mobile, sitting between the
device's native APIs and the developer's application logic, doing what it has always done.

PHP behaves the same as usual. With NativePHP, there's no new build target, and
no cross-platform abstraction layer: PHP is compiled separately for iOS and for
Android, with each platform's own toolchain.

The resulting application runs natively on the device.

### Familiar tools, new platform

Simon and Shane built NativePHP on top of Laravel.
Routes, controllers, models, views, events, and Eloquent all work as expected.
For the frontend, you can use Vue, React, Svelte, or whatever you already reach for.
There is a local SQLite database configured out of the box.
Applications run entirely offline by default, with no dependency on a network connection once installed.

Simon is direct about a practical detail: you technically need Xcode and
Android Studio to produce the native binaries, but with NativePHP, you never
have to actually use them: you write PHP and run a single command.

The getting-started flow he demonstrates live is:
1. `composer create-project` (or `laravel new`) to scaffold the project
2. One command to run the application via the Jump companion app
3. Scan a QR code on the device

You then have a native application running on a real phone, with no developer mode,
no provisioning profile, and no configuration.

### Edge: native UI without a web view

Simon distinguishes between two layers of UI. First, there's a web view
embedded in the app, where developers can use their standard HTML, CSS,
and JavaScript.

But there is a second layer called Edge (Element Definition and Generation Engine),
with which certain components bypass the web view entirely.

With Edge, you use Blade templates.
Developers declare components such as a top bar or a bottom navigation bar using
a syntax that resembles standard HTML. Edge compiles these templates into JSON
and passes that JSON to the native application layer.
The native layer uses the device's own rendering engine to produce components
that are indistinguishable from those in any other native app, as they're the
same native components.

The approach is similar to server-driven UI patterns used in large-scale native
applications, except that everything happens on-device.
There is no round trip to a server, no custom rendering code, and no compilation
step at build time. JSON generation in PHP is fast enough that the overhead is negligible.

### Plugin system

If NativePHP doesn't expose a native API yet, you can reach it through the plugin system.
A plugin is a Composer package that contains:

- PHP code that calls the native layer
- Swift or Kotlin (or any other native language) code that implements the native side
- A `nativephp.json` manifest that wires the two together

When the application is built, the plugin's native code is compiled in alongside
the rest of the application. You install a plugin the same way as any Composer package.

Simon announced a plugin marketplace at nativephp.com. Plugins are also published on Packagist.
He encouraged both open-source and commercial plugins, noting that building a
quality plugin is real work and premium pricing is appropriate for it.
The NativePHP team also provides a plugin dev kit to speed up development,
with tooling built around Claude Code.

During the Q&A, Simon confirmed that plugins are the way to integrate Apple
HealthKit and in-app purchases, with at least two contributors already working on the latter.

### Open source and roadmap

Simon and Shane launched NativePHP for mobile at Laracon EU in February 2024 as a paid package.
A few weeks before this talk, they open-sourced it entirely.
The project is now free to use, maintained by the two of them full-time without large-organisation backing.

Items on the roadmap include:

- **Background tasks**: PHP running while the app is in the foreground doing other things,
    and eventually while the app itself is in the background
- **Full native UI**: eliminating the web view entirely and building UIs
    declaratively using Blade or a similar syntax, with reactive behaviour
    driven by the native rendering engine
- **Performance**: the current request-response cycle runs at around 100 milliseconds,
    which Apple considers acceptable for UI interactions.
    With proof-of-concept work, they brought this down to 10 milliseconds

On the local-first question raised in Q&A: apps are already offline-capable by default.
The team is actively developing the synchronisation layer for server-client setups,
so that you only have to deploy an API server to get sync working locally, with minimal configuration.

Apps built with NativePHP are already in the iOS App Store, so Apple does allow it.
