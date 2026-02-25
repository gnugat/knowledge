# CQRS in Symfony: yes, but calm down

> **Talk Abstract**
>
> CQRS is often associated with complex, over-engineered systems. But in real-life Symfony apps, it can be a pragmatic tool to structure features, simplify code and separate concerns - when used right.
>
> In this talk, you'll see:
> - when and where CQRS brings real value in Symfony projects
> - how to structure commands, handlers, queries and DTOs in a maintainable way
> - practical integration with Symfony Messenger and validation
> - what to avoid: CQRS anti-patterns that create friction, not clarity

Speaker: Oskar Barcz
* [Slides](https://docs.google.com/presentation/d/13GVdUHDshBCCNDID6xQgTydyqEthnCIu5eFHII2GBFY/edit)

## Recap

Oskar Barcz points out that CQRS is everywhere (DDD practitioners use it, and junior developers encounter it as soon as they see a Handler class), yet people constantly associate it with over-engineering and complexity.
Oskar wants to show that, at its core, CQRS is a simple and pragmatic idea you can adopt without going anywhere near event sourcing, aggregate roots, or distributed systems.

### The Symfony \*Service hell

Oskar starts with a pattern almost every Symfony developer has written: a controller that does too much, refactored by extracting a service class.

![The common way: UserService with many methods](./020-cqrs-in-symfony-yes-but-keep-calm/00-the-common-way.png)

The `UserService` looks reasonable at first: a single class that handles `createUser`, `updateUser`, `updateUserBalance`, `disableUser`, `enableUser`, `removeUser`, `removeUserSilently`.
But according to Robert Martin's Single Responsibility Principle, a class should have only one reason to change.
That `UserService` has seven.
Change anything about how users are enabled, or how they are deleted, or how their balance is updated, and you touch the same file.
Oskar calls this the Symfony `*Service` hell: you moved code out of the controller, but you only shuffled the problem elsewhere.

### What CRUD doesn't capture

CRUD maps cleanly onto REST.
Create is a POST, Read is a GET, Update is a PATCH, Delete is a DELETE.

![CRUD mapped to REST endpoints](./020-cqrs-in-symfony-yes-but-keep-calm/01-rest.png)

But real applications are not pure CRUD.
"Enable user" is not a `POST /users` or a `PATCH /users/{id}` in any meaningful sense.
"Cancel booking", "Mark invoice as paid", "Generate monthly report" - these are business actions with a clear intention, which you can't express precisely with the REST vocabulary.

![All different logic we hide under different endpoints](./020-cqrs-in-symfony-yes-but-keep-calm/02-mixed-logic.png)

All that different logic ends up hidden under endpoints, and services get more and more methods over time, growing in complexity.

### Commands: intention and payload

With CQRS (Command Query Responsibility Segregation), you split things simply: either you are changing the system, or you are reading from it.
On the write side, each action becomes a **Command**: a small, immutable object that carries two things.

![Command = intention + payload](./020-cqrs-in-symfony-yes-but-keep-calm/03-command.png)

The **intention** is encoded in the class name itself: from `CreateUserCommand`, you know exactly what the system is being asked to do.
The **payload** is whatever data is needed to perform that action - for user creation, that is `$name` and `$email` (and an ID, generated upfront by the caller).
Commands are `readonly` classes; they should not change after construction.

Each Command has exactly one **Handler**, a class with a single `__invoke(CreateUserCommand $command): void` method that contains the business logic for that one use case.

![CreateUserHandler vs UserService](./020-cqrs-in-symfony-yes-but-keep-calm/04-command-handler.png)

The handler on the left does the same work as the `createUser` method inside `UserService` on the right.
The difference is what surrounds it: the handler has no other methods, no other reasons to exist.
If something changes in user creation, only `CreateUserHandler` changes.

### Easier to test, easier to reason about

Right away, you can test it more easily.

![Imagine writing test cases for both classes](./020-cqrs-in-symfony-yes-but-keep-calm/05-imagine-writing-test-cases.png)

To unit test a `UserService` with seven methods, you write test cases spanning all seven concerns in a single test file, which easily grows to thousands of lines.
To unit test `CreateUserHandler`, you write test cases for one thing.
For five edge cases in user creation, you get a focused, readable test file.
With this structure, you comply with SRP by default.

### The file structure and the controller

Oskar recommends putting Commands and their Handlers side by side under a `Command/` directory, Queries under a `Query/` directory, with the Controller, Entity, and Repository at their usual locations.

![File structure: SRP? ah yes!](./020-cqrs-in-symfony-yes-but-keep-calm/06-srp.png)

The controller shrinks to a pure HTTP layer.
It decodes the request, constructs a Command, dispatches it on the **command bus**, and returns a response.
It no longer knows which class handles the command or what it does internally.

![Controller using command bus: SRP? ah yes!](./020-cqrs-in-symfony-yes-but-keep-calm/07-srp.png)

### Queries don't need a bus

For the read side, a separate **Query** class can be a plain service with an `__invoke` method - and since controller method injection is supported in Symfony, the query object can be injected directly into the action method without going through a bus at all.

![GetUserByIdQuery as a plain service](./020-cqrs-in-symfony-yes-but-keep-calm/08-query.png)

The query class holds the repository dependency and knows how to fetch the data.
The controller method receives it as an injected argument, calls it with the relevant parameters, and returns the result.

![Controller with method injection: Yes, controller is nicer too!](./020-cqrs-in-symfony-yes-but-keep-calm/09-nicer-controller.png)

A separate Query object - a DTO wrapping filter parameters - is only worth creating when the query has enough parameters to justify it.
For simple lookups, the method parameter itself is sufficient.
Oskar's advice is to not create objects you don't need.

### The flow, and what the bus unlocks

Oskar shows how the architecture evolves in three diagrams.
First, the straightforward approach: Request → Controller → Repository → Response.
Then the service layer: an extra hop, but the same linear chain.
Then CQRS: the controller hands off to a command bus, which finds the specific handler, which calls the repository.

![Request → Controller → Repository → Response](./020-cqrs-in-symfony-yes-but-keep-calm/10-flow.png)

![Request → Controller → Service → Repository → Response](./020-cqrs-in-symfony-yes-but-keep-calm/11-flow.png)

![Request → Controller → Command bus → Specific handler → Repository → Response](./020-cqrs-in-symfony-yes-but-keep-calm/12-flow.png)

With the bus, you start getting more out of CQRS.
When commands are dispatched synchronously, the handler runs in the same request and the response waits for it.
But the bus can also dispatch commands **asynchronously**: the HTTP service acknowledges the request immediately, and a separate worker picks up the command and executes the handler out of band.

![Async: HTTP service responds immediately, worker handles the command](./020-cqrs-in-symfony-yes-but-keep-calm/13-flow.png)

![HTTP service / Worker boundary with user gets response in milliseconds](./020-cqrs-in-symfony-yes-but-keep-calm/14-flow.png)

When generating a monthly report over millions of transactions, the user no longer has to wait five minutes for an HTTP response.
The user gets an acknowledgement in milliseconds, and the worker does the heavy lifting whenever it can.
You get this infrastructure out of the box with Symfony Messenger (which Symfony Mailer already uses under the hood), with support for Doctrine, RabbitMQ, Amazon SQS, and more.

### But do you need it?

Oskar then shows an iceberg slide, on purpose.

![...but do you need it?](./020-cqrs-in-symfony-yes-but-keep-calm/15-is-it-needed.png)

With CQRS, you can do event sourcing, read models, write models, sagas, distributed workers, and independent scaling, but all of it is optional.
You can use the core of the pattern (one class per intent, a bus to dispatch it, a handler to execute it) without any of the advanced machinery.

### What CQRS is

To conclude, Oskar lists everything you can get from the pattern.

![CQRS is... real unit testing, (a)sync, independent scaling, code segregation, logic segregation, code reusability, centralized validation, event sourcing, improved observability](./020-cqrs-in-symfony-yes-but-keep-calm/16-conclusion.png)

* real unit testing, because handlers are small and focused
* sync or async execution, because the transport is hidden behind the bus
* independent scaling, because workers can scale separately from the HTTP service
* code and logic segregation, and code reusability between handlers
* centralized validation through bus middleware
* improved observability, because every intent is a named, loggable object
* a path to event sourcing, if the application ever needs it

But Oskar insists that you don't need any of these to benefit from the pattern.
At its simplest, CQRS is just a discipline (one class, one purpose, one reason to change), and with that discipline alone, your code is easier to read, test, and maintain.
Pick what you need and leave the rest for when you actually need it.
