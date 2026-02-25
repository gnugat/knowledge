# Strategic DDD

> **Talk Abstract**
>
> Domain Driven Design focuses on modelling the domain logic and helps us to map the business requirements to our software. We'll discuss the terminology and take a look at what Domain Driven Design is and see how you use it to make software that meets the needs of its users. Most people seem to concentrate on the tactical patterns in DDD, but the strategic side is where the most benefit can be found. I will concentrate on the on these strategic considerations, particularly the importance of communication at all levels of the project so that by the end of this session you will be better positioned to create excellent, maintainable applications.

Speaker: Rob Allen
* [Slides](https://akrabat.com/talks/strategic-ddd/)

## Recap

Rob Allen opens with a moment of parental humility: his son was convinced nobody would show up to this talk, certain that everyone would be next door attending Pauline Lafitte's session. The room is packed, so he takes a photo to prove his son wrong.

### The book and its two sides

Eric Evans published Domain Driven Design in 2003, and Rob considers it one of the rare technical books from that era still worth reading today. It is slightly older than Symfony and not quite as old as PHPUnit. Its subtitle explains why it's still relevant: *Tackling Complexity in the Heart of Software*. Nobody has solved that problem yet: Rob observes that it's quite difficult to vibe-code your way to a maintainable piece of software, and that keeping it maintainable is the hard part.

In DDD, you look at complexity from two complementary angles. The **strategic** side covers the big picture: the direction of the business, how it operates, and how to design software aligned with its problems. The **tactical** side covers the implementation details: design patterns, how to structure code. In this talk, Rob focuses exclusively on the strategic side, as he believes that's where you get the most benefit.

### Domains and models

Humans cope with reality's overwhelming detail by building *mental models* - simplified representations of the things we think we know. An optical illusion is simply a case where reality does not match your mental model.

We do the same when building software. The real world is large and complicated, and we don't need all of it in our software. We create models to represent the portion of the problem space we actually care about.

Rob's favourite illustration of a well-crafted model is the London Tube Map, designed by Harry Beck in 1931 to solve a specific problem: passengers could not work out how to change at the right station. With Beck's map, passengers could finally work it out. Rob notes that it's also a terrible geographic map: civil engineers can't use it to measure tunnel lengths or locate actual track. And that's fine, as for Rob, a good model is one with which you solve one particular problem well, without pretending to solve anything else.

**The domain** is the subject of the software project: the real-world processes and subject matter the software will address. Rob also calls it the *problem space*. The people who understand it are the domain experts, who are not necessarily the developers. Rob works in fintech and insurance, and is candid that he finds insurance uninteresting and is rubbish at it. The domain experts are the people he leans on to understand the problem.

**The domain model** is the team's shared representation of that domain: a simplification expressed through diagrams, words, and code. Rob describes the model as the *understanding* behind all of them, rather than any single one. The team uses it to pass core domain knowledge from the experts to the rest of the project team.

In early modelling work, Rob starts with simple sketches: words written down, boxes drawn around them, lines connecting them. Broad concepts start to appear, with relations between them: Passenger, Ticket, Journey, Start, Destination, Station, Zone.

![Domain model expressed as a diagram: Passenger, Ticket, Journey, Start, Destination, Station, Zone](./005-strategic-ddd/00-diagram.png)

### Ubiquitous Language

To extract domain knowledge, you need to talk to domain experts, and language is treacherous. Rob invokes Oscar Wilde's observation that the English and Americans have everything in common nowadays except language. Two parties can use the same word and mean subtly different things. In software, when nobody notices that mismatch, you end up with an expensive defect.

To solve this, DDD introduces the **Ubiquitous Language**: a common vocabulary, agreed upon and understood by everyone on the project. When any team member - developer, business analyst, QA engineer, support engineer - uses a domain term, every other person on the team should know exactly what it means.

Rob treats this as the single most important idea in the entire book - the part worth reading if you read nothing else. We've all done it: you hear a term, assume you know what it means, code against that assumption, and never verify that your understanding matches what the domain expert intended.

You need to use the language throughout the entire software lifecycle: in conversations with business people, specifications, code, test cases, QA reports, support tickets, everywhere. Rob belabours this point intentionally.

To establish this common language, you need to genuinely communicate, and Rob uses this to gently push back on the developer stereotype. Many developers enter the field believing they are introverts who will never need to talk to another human. Rob considers this nonsense. The best communicators he knows are excellent software developers, because code is itself a form of communication, and when you want to write the best code, you also want to understand the problem deeply. He argues that, as a developer, learning to communicate well is the best investment you can make in your career.

The longer a misunderstanding goes unnoticed, the more it costs. If you catch and correct it at design time, it's cheap, but if you only find it in QA and have to rework backwards, it's very expensive.

### Knowledge Crunching and Event Storming

The DDD term for extracting domain knowledge from business people and encoding it in the model is *Knowledge Crunching* - a phrase Rob openly dislikes but accepts as established terminology.

The most widespread technique for this activity is **Event Storming**, which has been around since 2012. Rob finds it useful because it is interactive and simple, and simple tools work well with business stakeholders.

It's deliberately low-tech: post-it notes on a wall. Rob prefers in-person sessions, as ideas come together by chance when people share a physical space, in a way that doesn't happen as well on a Zoom call.

![Event Storming session in person: post-it notes on a whiteboard, with orange events, blue commands, and yellow actors](./005-strategic-ddd/01-event-storming.png)

During the session, participants list the *events* in the process (things that happen) on orange cards. Around each event, participants identify:

- **Commands** (blue): what caused the event
- **Actors** (yellow): who caused it
- **Read models and business processes**: what is displayed as a result, and which processes are involved

Anyone in the room can contribute: anyone can say "what about that thing?", write it on a card, and stick it on the board. That way, experts reliably share the implicit knowledge they carry in their heads, even what they had never put into words before.

Once the events are established, Rob uses **User Story Mapping** to turn them into structured requirements. User activities run horizontally across the top; user stories for each activity run vertically downward. Horizontal lines mark user-measurable outcomes - the boundary of the MVP, of phase two, and so on. Rob's practical guidance: only worry about now and next. By the time phase three is relevant, the world will have changed anyway.

The output of this work eventually lands in a task-tracking tool - probably Jira.

### Bounded Contexts

Rob has never seen software get smaller over time. With new features, the business reaches new markets, which come with new complexity, and if nobody manages that complexity, the domain model loses its integrity: terms become blurry, classes take on more responsibilities, and the model gets diluted.

To prevent this, DDD introduces the **Bounded Context**: the deliberate decision to maintain multiple domain models - one per major section of the application - each covering only the concepts and language relevant to that section.

In a sales context, a prospective buyer might be a *lead*. After purchase, the same person becomes a *customer*. If you put both in a single unified model, you get confused by the two representations. With two separate bounded contexts, `Lead` and `Customer` are distinct classes with distinct responsibilities, and each model stays coherent.

Without bounded contexts, your application ends up as what the technical literature calls a **Big Ball of Mud**. Rob observes that the term appears in an academic paper, which apparently makes it an official technical term.

You can implement bounded contexts in many ways: a monolith with internal module boundaries, explicit modules, or microservices.

### Context Maps

**Context Map** is DDD's term for documenting the full picture: the set of bounded contexts in the application and the relationships between them. Rob acknowledges the term straightforwardly: "we say Context Map because it sounds more professional. That's the only reason we do it."

![Context maps: Marketing, Sales, Booking, and Legacy as bounded contexts, with concepts such as Lead, Ticket, Passenger, Journey, and User flowing between them](./005-strategic-ddd/02-context-maps.png)

A context map for a transport booking system might show a Marketing context (Channels, Campaigns, Subscribers, Newsletters), a Sales context (Notes, Messages, Quotes, Leads), a Booking context (Payments, Tickets, Passengers, Journeys), and a Legacy context (Users, Registration, Auth). With it, you can see at a glance the relationships between contexts: which concepts are shared, and which flow from one to another. If you inherit an existing application rather than build a greenfield one, you can use the context map to discover and document it.

### Conclusion

Rob closes with a quote from Nick Tune: "Domain-Driven Design is about creating shared understanding of the problem space. It's reinforced ubiquitously by conversations, code, and diagram."

Throughout the talk, Rob keeps coming back to collaboration. Business people understand their problems far better than developers do. If you work closely with them, exploring their processes, getting them to share their implicit knowledge, building a shared language, and keeping the resulting models within clear boundaries, you end up with software that is more effective, more maintainable, and more genuinely aligned with what users need.
