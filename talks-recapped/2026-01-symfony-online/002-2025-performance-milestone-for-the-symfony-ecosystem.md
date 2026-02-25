# 2025: Performance Milestone for the Symfony Ecosystem

> **Talk Abstract**
>
> The Symfony ecosystem is constantly evolving to ease developer experience and optimize application efficiency. New Symfony components, such as JSON Streamer, are at the forefront of this evolution, raising the bar for modern web application performance.
>
> We'll take a modern application built with API Platform and supercharge it, showcasing how this new component, along with the efficiency of FrankenPHP in worker mode, can be used to achieve significant performance gains. This talk will provide concrete benchmarks and practical use cases, demonstrating how you can build faster, more efficient applications.

Speaker: Antoine Bluchet
* [Slides](https://speakerdeck.com/soyuka/2025-performance-milestone-for-the-symfony-ecosystem)

## Recap

Antoine Bluchet opens with a moment of collective celebration: twenty years of Symfony. A round of applause is requested, and duly given.

### The trick Symfony components share

Antoine quickly moves on from the anniversary to one of the biggest architectural shifts in the framework's history, between Symfony 1 and Symfony 4. Symfony 1 was monolithic and XML-heavy. With Symfony 4 came Flex and the component model: you pick the pieces you need, like Lego, and assemble them into exactly what you want. According to Antoine, this made the framework more approachable, more adaptable, and meaningfully more performant.

Most of that performance comes from an old trick, already used in Symfony 2 for the **Dependency Injection Container**: compile your configuration into plain PHP, dump it to the `var/cache` folder, and load it directly from disk on every request, so nothing needs to be parsed or resolved again. The container code is the same today as it was back then.

What is surprising is how many other components in the ecosystem have adopted the same strategy. Routing dumps its URL matching logic to a generated PHP file. Config, ExpressionLanguage, and Translation all do the same. Twig compiles templates to PHP classes. In each case, you pay the compilation cost once, and get dramatically faster runtime execution.

### JSON Streamer: the newest addition

The latest component to join this family is **JSON Streamer**, brought to Symfony by Mathias Arlaud. Instead of walking an object graph at runtime and serialising it incrementally, JSON Streamer analyses the structure of your class ahead of time, generates the PHP code that will write the JSON (a sequence of `echo` calls, quoted keys, values), and dumps it to cache. At runtime, streaming is as fast as PHP can execute straight-line code.

On a large collection of products, Antoine measured JSON Streamer at around **ten times faster** than the Symfony Serializer, with **50% less memory usage**, which makes it particularly well-suited to large volume responses. In a Blackfire comparison on a collection of one million elements, four seconds less were spent in normalisation.

Beyond raw throughput, streaming also changes how fast the response feels. With traditional serialisation, the entire response must be assembled in memory before the first byte is sent, whereas with streaming, the browser can start processing JSON immediately. If you show the user the total item count while the rest of the collection is still loading, the application feels responsive in a way that no amount of server-side tuning can replicate.

There are some caveats. If an error occurs mid-stream, the response will stop abruptly and the HTTP 500 page may be appended to the partially-delivered JSON, which is not ideal for clients. The maintainers are working on a fix. JSON Streamer also requires **public properties** on the classes it serialises, since generating static PHP code that reaches into private state would be impractical. Customising the output takes more work than writing a custom Normalizer, though there are escape hatches.

### Customising the output

Inside API Platform, collections are serialised as JSON-LD, which requires an `@id` field containing a URI rather than a bare identifier. Building that URI at compile time is not possible, since it depends on runtime context. JSON Streamer handles this via two interfaces. A **property metadata loader** declares synthetic properties: fields that have no corresponding class property but will appear in the JSON output. Each synthetic property can be given a type and a **value transformer** that is called at runtime to produce the actual value. The time spent in the transformer is runtime cost and will not be cached, but for a URI built from an API Platform IRI generator, that is exactly the right trade-off.

You can use the component in **API Platform 4.2**, by adding a single `#[JsonStream]` flag to enable streaming for a given resource. The public properties requirement still applies.

### Performance improvements still in progress

There's more performance work in flight, and Antoine mentions two pull requests worth following.

The first one is for the **Object Mapper** component, which people often use alongside JSON Streamer to translate Doctrine entities into the flat, public-property structures that streaming requires. With the proposed change, the mapping logic is dumped to PHP at compile time rather than resolved on every request, for a projected **50% performance improvement** ([PR #52905](https://github.com/symfony/symfony/pull/52905)).

The second one is for the **Serializer** itself. Tobias Nyholm is working on a code-generation approach to normalizers: someone first proposed the idea in a pull request almost ten years ago, and it's finally getting serious attention. The projected gain is **87%** ([PR #61515](https://github.com/symfony/symfony/pull/61515)). Antoine explains that the difficulty lies with people: generated PHP code is opaque and hard to review, so reviewers hesitate to merge it. He asks the community to go to these pull requests, leave a comment, signal their interest, and help the reviewers feel it is worth the effort.

### FrankenPHP with Docker

Partway through, Antoine introduces himself: he is Antoine Bluchet, known online as Soyuka, the API Platform release manager and CTO at Les-Tilleuls.coop, a cooperative that funds the equivalent of two full-time jobs on open source every year. He mentions it because the benchmarks that follow come from real client work.

A client asked Antoine to speak at a Sylius event and benchmark FrankenPHP, and that work became the practical core of this talk. To get started with FrankenPHP via Docker, extend the official image, install the PHP extensions you need, and set a single environment variable to activate worker mode.

![FrankenPHP with Docker: a Dockerfile extending dunglas/frankenphp:php8.5, installing extensions, and setting FRANKENPHP_CONFIG to activate the worker](./002-2025-performance-milestone-for-the-symfony-ecosystem/00-docker.png)

The entire FrankenPHP configuration is exposed through environment variables, so you can build the image once and change the behaviour (including the number of workers, or whether the worker mode is on at all) simply by relaunching the container with different environment variables. A watch mode is available in development to restart workers automatically on code changes. Antoine points to Kevin Dunglas' talk for the full deep-dive.

Antoine gives two practical tips: send logs to stderr (the system default, and Symfony's default too), and tune the number of workers manually: start low, increment, check CPU and memory saturation, repeat.

Antoine ran the benchmarks on a fully hosted environment, to avoid laptop interference. Nginx with PHP-FPM and FrankenPHP without worker mode are **effectively identical** in requests per second. Enable FrankenPHP's worker mode and throughput **roughly doubles**, because the framework container, class autoloading, and bootstrap are kept in memory across requests rather than rebuilt for each one. Latency improves proportionally.

### PHP extensions in Go

In the final section, Antoine talks about a different kind of performance work. Since FrankenPHP is written in Go, you can write **PHP extensions in Go** for it, and Antoine finds this genuinely exciting.

![PHP Extensions in Go: Go ecosystem is awesome, frankenphp extension-init scaffolder, declare PHP functions in Go comments](./002-2025-performance-milestone-for-the-symfony-ecosystem/01-symfony.png)

The workflow is: write a Go function, add special comments declaring the PHP function signature it should expose, run the `frankenphp extension-init` scaffolder, and then build a custom FrankenPHP binary with `xcaddy`. The resulting binary includes your new PHP function, which calls directly into your Go code.

A client was generating QR codes using a PHP library that was not doing things properly. Antoine took a well-regarded Go QR code library, wrapped it as a PHP extension, and measured the result: **twice as fast, with significantly less memory usage**. He built a small web interface with an LLM ("I'm lazy"), so the audience could try it live.

![Go code for the QR code extension shown in vim, with the export comment declaring the PHP function signature](./002-2025-performance-milestone-for-the-symfony-ecosystem/02-go-code.png)

With the Go ecosystem's small, fast, composable libraries, the pattern is useful well beyond QR codes. It's a little surprising to see Go code in Vim at a PHP conference, but Antoine's point is that PHP developers don't have to stay within PHP for everything. With FrankenPHP, you can be a "PHPolyglot", reaching into whatever language solves your problem best and exposing the result as an ordinary PHP function.

### Conclusion

Throughout the talk, Antoine comes back to an idea used in Symfony for fifteen years: if you know the shape of your data at compile time, you can generate the code that handles it and pay the cost once. With JSON Streamer, Object Mapper, and the upcoming Serializer work, that idea gets applied to new areas. With FrankenPHP's worker mode, the same logic is applied at the process level, keeping the framework warm across requests, and with PHP extensions in Go, at the language runtime level.

You can already use these tools, the benchmarks come from real projects, and what's left is to get the pull requests reviewed and merged.
