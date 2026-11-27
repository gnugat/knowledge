# Mercure 1.0: Real-Time Symfony, Eight Years On

> **Talk Abstract**
>
> Eight years ago, Mercure was born: an open-source protocol and Go server
> designed to bring the power of real-time to any web architecture, especially
> ecosystems like PHP that don't natively support persistent connections.
>
> Symfony quickly adopted Mercure as its official solution for real-time features.
> Today, Mercure has become an essential standard, powering hundreds of production
> projects, from startups to enterprise accounts.
> Fully integrated into Symfony (via Symfony UX) as well as API Platform, and
> bundled by default in FrankenPHP, Mercure radically simplifies the developer
> experience.
> Whether you are building collaborative editors (Google Docs style), syncing
> instant dashboards, notifying your users when a background task finishes, or,
> more recently, streaming LLM tokens and tracking AI agent progress, Mercure
> stands out as the ideal solution.
>
> Today, we are releasing Mercure 1.0 along with a brand-new Symfony integration!
> This protocol overhaul leverages the latest web standards, "URL Pattern" and
> "OAuth Rich Authorization Requests," to make developing AI and real-time
> features even simpler, more powerful, and more secure.
> This new version also brings optional compatibility with OAuth and OIDC servers.
>
> Join me during this talk to discover all the new features in this latest release
> of Symfony Mercure, and make your apps more interactive than ever!

Speaker: Kévin Dunglas (dunglas)
* [🐙 github](https://github.com/dunglas)
* [🦣 mastodon](https://mastodon.social/@dunglas)

## Recap

dunglas is going to talk to us about the planet Mercury, I think.

### An alternative to WebSockets

With Mercure, you keep open connections between your clients and your server.
It's like WebSockets, except it's entirely based on HTTP standards
(Server-Sent Events).
That means you don't need a library in PHP or JavaScript to use it:
it's all native, and you can keep and manage thousands of open connections.
There's overhead with WebSockets: if you want blazingly fast, go with SSE.

![There's overhead with WebSockets. If you want blazingly fast, go with SSE (Mercure)](./022-mercure-1-0-real-time-symfony-eight-years-on/01-websockets-overhead.jpg "There's overhead with WebSockets. If you want blazingly fast, go with SSE (Mercure)")

*There's overhead with WebSockets. If you want blazingly fast, go with SSE (Mercure)*

### The hub

The only thing you need is a "hub" that keeps running between requests
to keep the connections alive.
That's what the Mercure Hub does, and it's built into FrankenPHP,
so there's nothing to install.

![Mercure in a few words: it's like websockets, except it's entirely based on HTTP standards (Server-Sent Events), which means you don't need a library in PHP or JavaScript to use it: it's all native! The only thing you need is a "Hub" that keeps running between requests, to keep the connections alive (which is what the Mercure Hub does, and it's included in FrankenPHP)](./022-mercure-1-0-real-time-symfony-eight-years-on/00-in-a-few-words.jpg "Mercure in a few words: it's like websockets, except it's entirely based on HTTP standards (Server-Sent Events), which means you don't need a library in PHP or JavaScript to use it: it's all native! The only thing it requires is a \"Hub\" that keeps running between requests, to keep the connections alive (which is what the Mercure Hub does, and it's included in FrankenPHP)")

*Mercure in a few words: it's like websockets, except it's entirely based on HTTP standards (Server-Sent Events), which means you don't need a library in PHP or JavaScript to use it: it's all native! The only thing you need is a "Hub" that keeps running between requests, to keep the connections alive (which is what the Mercure Hub does, and it's included in FrankenPHP)*

### Use cases

With Mercure, you can build reactive UIs: live dashboards, chats, notifications, etc.

![With Mercure, you can build reactive UIs: live dashboards, chats, notifications, etc](./022-mercure-1-0-real-time-symfony-eight-years-on/02-use-cases.jpg "With Mercure, you can build reactive UIs: live dashboards, chats, notifications, etc")

*With Mercure, you can build reactive UIs: live dashboards, chats, notifications, etc*

### Integration

On the Symfony side there's a bundle,
and you can dispatch updates in 4 lines of code.
On the client side, it's natively supported by browsers.

TIL there's a new web standard for URL patterns.

It wasn't a topic I was familiar with,
but dunglas is great at explaining things and getting you excited about them.
Now I want to try this at home!
