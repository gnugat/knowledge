# Let's Build A Raffler With WebSockets!

> **Talk Abstract**
>
> In this talk, I'll tell you how I built the raffler for our AmsterdamPHP meetups using WebSockets. We'll cover several real-time protocols and their limits and advantages.
>
> Then, we'll move on to a whole lot of async PHP implementation using Ratchet for WebSockets. If you've ever wanted to learn how to build something for multiple users communicating in real time, this simple and fun use case is for you.

Speaker: Pauline Vos
* [Slides](https://www.canva.com/design/DAFJx_6OETo/YJFQf1RgMj4AB2ulkJsAOQ/edit)

## Recap

Pauline Vos - Senior Software Engineer at MongoDB, AmsterdamPHP organiser, and known across the PHP community for her Git talks - opens by admitting that, with the dramatic conference intro music, it sounds like something badass is coming, but really, we're just going to build a raffler.
That raffler is a real thing she built for the AmsterdamPHP meetup a couple of years ago, and she describes it, with affection, as "not super stable, but fun to talk about".
She deliberately keeps the scope small: an introduction to WebSockets, a short survey of real-time communication protocols, and a stripped-down implementation.
She skips security best practices and exhaustive error handling, and only shows enough to understand how it works and why it's interesting.

### Functionality and requirements

The raffler has a simple flow, as illustrated in the functionality slide.

![Functionality: 1. host starts a raffle, 2. players join the raffle, 3. a winner is picked at random, 4. winner is announced](./004-lets-uild-a-raffler-with-web-sockets/01-functionality.png)

The requirements show where the engineering challenge is.

![Functionality vs Requirements: players join using a code, player list is shown, every player is notified, all in real time](./004-lets-uild-a-raffler-with-web-sockets/02-requirements.png)

There are two screens: a presenter screen on a laptop and player screens on phones.
Players join with a code, the presenter screen updates as players arrive, and everyone is notified immediately when a winner is picked.
The key constraint is the last one: **all in real time**.

Pauline rules out two naive approaches right away.
Page refresh is obviously not real-time - players would have to manually reload to see if they won.
With polling (making a request to the server every few seconds), you get closer, but it's still not genuinely real-time, and you send a constant stream of unnecessary requests.

### The real-time communication landscape

Before committing to WebSockets, Pauline surveys a few alternatives.

**WebRTC** is a Google protocol designed for streaming media - audio, video, peer-to-peer - which makes it a poor fit for a text-based message-passing use case like a raffler.

**Mercure** is the Symfony-adjacent option, written by Kévin Dunglas.
With Mercure, real-time communication is a layer on top of HTTP: you publish updates with a POST request and subscribe by opening a server-sent event stream.
You get HTTP/2 features like multiplexing and caching, and crucially, automatic reconnection with event replay: if a client drops its connection and reconnects, it can receive all the events it missed and rebuild its state.
Pauline notes she still plans to rewrite the raffler in Mercure one day.

With **Live Components**, shipped with Symfony and inspired by Laravel's LiveWire, you take yet another approach: Ajax requests trigger server-side rendering of components, and the resulting HTML is used to mutate the DOM.
A fair number of hands went up in the audience when she asked who uses it.

Pauline considers all three valid tools for the right problem, but for the raffler, she chose WebSockets, and spends the rest of the talk explaining why and how.

### WebSockets: full duplex tunnels

Pauline describes WebSockets as a conversation.

![WebSocket conversation: "hey I wanna start a raffle" → "ok, the code is 2738" → "hey, Alice joined" → "...so did Bob" → "who's the winner?" → "Bob!" - alongside the WebSocket pitfalls list](./004-lets-uild-a-raffler-with-web-sockets/03-websockets.png)

A WebSocket is a persistent tunnel opened between a client and a server.
What makes it particularly suited to this use case is that it is **full duplex**: both sides can send messages simultaneously, without waiting for the other to finish.
This is different from half duplex (two-way but not simultaneous) and simplex (one-way only).
For a raffler, the server can push "Alice joined" to the host screen at any moment, without the host having to ask.

However, WebSockets are deliberately bare-bones: once the tunnel is open, you get nothing else.
Everything else has to be handled by the application or a library:

- no authentication
- no message protocol (no prescribed message format)
- no caching
- no session handling
- no automatic reconnection or state reconciliation

For that last point, Mercure is the better option.
With WebSockets, if a client drops and reconnects, it has to rebuild its state from scratch.

### Building the server with Ratchet

For the PHP WebSocket server, Pauline uses **Ratchet**, a library of components for building WebSocket servers.
It comes with session handling via Symfony sessions, and hides the low-level protocol details, so you can focus on message logic in the application code.

She notes that Ratchet was actively maintained when she built the raffler two to three years ago, but since then, deprecation warnings have piled up.
There is now a community effort to bring it up to date with PHP 8.4 and beyond - a good opportunity for anyone looking for an open-source contribution.

The core of the server is a class implementing Ratchet's `MessageComponentInterface`.

![Raffler class implementing MessageComponentInterface with onMessage, onOpen, onClose, onError methods](./004-lets-uild-a-raffler-with-web-sockets/04-raffler.png)

The interface has four methods:

- `onMessage(ConnectionInterface $from, $msg)` - a message arrived on a connection; handle it and respond
- `onOpen(ConnectionInterface $conn)` - a new connection was established; attach it to the client store
- `onClose(ConnectionInterface $conn)` - a connection closed; detach it
- `onError(ConnectionInterface $conn, \Throwable $e)` - an error occurred; close the connection

In the basic implementation, `onMessage` delegates to a `MessageHandler` and sends back `"Pong"`.
The `$clients` property is an `SplObjectStorage` that tracks all open connections.

### The entry point

You only need a few lines to start the server.

![Entry point: $app = new App('localhost', 8080); $app->route('/', new Raffler(new MessageHandler()), ['*']); echo "Starting raffle server at localhost:8080\n"; $app->run();](./004-lets-uild-a-raffler-with-web-sockets/05-entry-point.png)

A Ratchet `App` is instantiated with a host and port, the `Raffler` is registered at the root route, and `$app->run()` starts the event loop.
That's all you need to have a running WebSocket server in PHP.

### The message protocol and raffle logic

Because WebSockets impose no message format, Pauline defines her own: every message is a JSON object with a `message` key holding the message type, plus any payload fields needed for that type.
For example, a `raffleStarted` message also carries the join code; a `newPlayer` message carries the player's username.

The `MessageHandler` JSON-decodes incoming messages, reads the `message` key, and dispatches to the appropriate case via a switch statement.
The full raffle lifecycle relies on three message types:

- `registerHost` - starts the raffle pool, sends back `raffleStarted` with the join code
- `registerPlayer` - validates the join code, adds the player, notifies the host with `newPlayer` and the player with a join confirmation
- `pickWinner` - selects a winner at random, sends `"You won"` to the winner and `"Better luck next time"` to everyone else

The `RafflePool` class owns the raffle state: a connection reference to the host, and an array of `Player` objects keyed by hashed username (to prevent duplicates).
A `Player` is a thin decorator around `ConnectionInterface` that makes it easy to call `send()` on a named participant.

### Demo: WebSocket King and a live raffle

For local testing, Pauline recommends **WebSocket King**, a browser-based tool with which you can open multiple named WebSocket connections simultaneously and save reusable payloads.
In the live demo, she opens one connection as the host (`registerHost`), receives back `raffleStarted` with join code `1234`, then opens two player connections (`registerPlayer`), and finally triggers `pickWinner` from the host - illustrating the full conversation in real time across three browser tabs.

Pauline closes the talk with a surprise: she runs a real raffle live from the stage, using the actual amsterdamphp.nl raffler.

![Live raffle on stage with QR code for the audience to join](./004-lets-uild-a-raffler-with-web-sockets/06-demo.png)

Audience members joined by scanning the QR code or going to `raffles.amsterdamphp.nl/join` and entering the join code.
Two prizes were on offer: a license key to Pauline's upcoming Git Legit course, and a hamper of MongoDB swag.
The winner of the MongoDB swag was Ilona; the Git Legit license key went to whoever the second draw landed on.

Pauline shows that you don't need a distributed message broker or a complex infrastructure setup for real-time multi-user communication in PHP.
With a WebSocket server, Ratchet, a clear message protocol, and a handful of classes, she built something that works, is fun to demo, and serves a real community purpose - even if it occasionally drops connections when phones go to sleep.
