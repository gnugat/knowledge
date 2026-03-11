# A Year of Symfony, Hello Symfony 8

> **Talk Abstract**
>
> So many things happened in Symfony during the last 6 months!
> Let's look at what's new: three brand-new components (JsonStreamer, JsonPath, and ObjectMapper),
> expanding use of PHP attributes in Commands and Dependency Injection,
> and the ongoing work to consolidate configuration formats down to a single, tooling-friendly approach.
> And of course: hello Symfony 8!

* Similar to `20 years of Symfony, PHPverse 2025`, see [video](https://www.youtube.com/watch?v=7IVDUnvvhmc)

Speaker: Nicolas Grekas
* [Twitter/X profile](https://twitter.com/nicolasgrekas)

![Title slide](./030-a-year-of-symfony-hello-symfony-8/00-title.png)

## Recap

Nicolas Grekas goes quickly through the last six months of Symfony development, from the final feature release of the 7.x line to the first major in two years: Symfony 8.
Nicolas presents Symfony 8 as intentionally "boring": all the new features were added in 7.4, and in 8.0, the core team removed deprecated code, and now requires PHP 8.4, to benefit from its quality-of-life improvements such as native lazy objects and improved type safety.
There's one notable exception to the "no new features" rule: since versions ending in `.4` don't get new components, the new components are added in 8.0.

![Changes in the last 6 months slide](./030-a-year-of-symfony-hello-symfony-8/01-changes.png)

To give an idea of the pace: in just six months, there were 4k files changed, +188/-78 features, 475 minor improvements, 513 merged PRs, and 342 bug fixes (and that's excluding the addition of the emoji database).

### JsonStreamer

The `JsonStreamer` component addresses a performance gap in the existing `Serializer`: for large JSON payloads, the standard encode/decode approach holds the entire document in memory.
JsonStreamer instead generates PHP code that reads or writes JSON in a streaming fashion, almost byte by byte, using PHP generators internally.

The public API is built around three interfaces (`StreamWriterInterface`, `StreamReaderInterface`, and `ValueTransformerInterface`), but for most use cases the entry point is simply annotating a DTO with `#[JsonStreamable]`.

![JsonStreamer slide](./030-a-year-of-symfony-hello-symfony-8/02-json-streamer.png)

The performance gains are significant: serialization is around 10x faster than the Serializer component with 50% less memory, and deserialization is around 10x faster with 90% less memory.
In practice, the API Platform team reported that the share of request time spent on serialization dropped from 83% to 45% after adopting it.

There are two more attributes.
`#[StreamedName]` customises the property name in the JSON output (equivalent to `#[SerializedName]` in the Serializer).
`#[ValueTransformer]` applies a transformation callable during encoding or decoding, accepting either a plain PHP function name or a static method reference.

Types are declared explicitly using the `TypeInfo` component (e.g. `Type::list(Type::object(User::class))`), so the code generator can produce specialised, allocation-free PHP for each type.

It is less flexible than the Serializer (no `#[Groups]` support, no recursive transformer application) but significantly more capable for performance-critical scenarios such as large API responses or bulk data imports.
The component was released as experimental in Symfony 7.3.

### JsonPath

A companion `JsonPath` component was released alongside JsonStreamer, implementing RFC 9535 for querying JSON documents.
It follows the same crawler pattern as the existing `DomCrawler` component for HTML/XML.

```php
$crawler = new JsonCrawler($json);

// basic path navigation
$crawler->find('$.store.book[0].title');

// descendant queries
$crawler->find('$..author');

// filter expressions
$crawler->find('$.store.book[?(@.price < 10)]');
$crawler->find('$.store.book[?match(@.author, "[A-Z].*el.+")]');
```

For programmatic query construction, a fluent `JsonPath` builder is also available, chainable via `->key()` and `->index()` calls.
All results are returned as arrays.

### ObjectMapper

The `ObjectMapper` component handles the common task of transferring data between objects of different classes, typically DTOs crossing the boundary between layers of an application.
Rather than writing manual mapping code property by property, the `#[Map]` attribute on the source class describes how each property should be transferred.

![ObjectMapper slide](./030-a-year-of-symfony-hello-symfony-8/03-object-mapper.png)

The class-level `#[Map]` attribute declares the target class.
At the property level, `target` renames the destination property, `transform` applies a callable before writing (e.g. `strtolower`), and `if` makes mapping conditional at runtime.
You can then map in one line: `$mapper->map($dto, User::class)` to create a new object, or `$mapper->map($dto, $existingUser)` to update one in place.

With a `TargetClass` condition, the same source class can be mapped differently depending on the destination, for example omitting sensitive fields when mapping to a public profile class.
The `ObjectMapperInterface` is automatically autowired.

The component also handles recursive and cyclic object graphs, and supports services for complex transformation or condition logic.
It was released as experimental in Symfony 7.3.

### Commands as DTOs

The core team keeps reducing boilerplate with PHP attributes, this time in the Console component.
Commands no longer need to extend the `Command` class: a plain class with `#[AsCommand]` and an `__invoke()` method is enough.
In the simple form, `#[Argument]` and `#[Option]` go directly on the `__invoke` parameters, with types and default values determining whether each is required or optional.

For richer interaction, Nicolas highlights the DTO approach: `__invoke` accepts a single DTO annotated with `#[MapInput]` (so that it gets populated from the command's input), and all the argument/option/prompt declarations live on the DTO's properties.

![Commands using attributes slide](./030-a-year-of-symfony-hello-symfony-8/04-command-attributes.png)

`#[Argument]` maps a property to a positional argument, `#[Ask]` attaches a prompt label (with an optional `hidden: true` for passwords), and `#[Interact]` marks a public method to run during the interaction phase (replacing the previous `extend Command` + override `interact()` pattern).
In the example, a random password is generated and copied to the clipboard when the user skips that field.

![Commands DTO slide](./030-a-year-of-symfony-hello-symfony-8/05-commands-dto.png)

`#[Argument]` and `#[Option]` also accept backed enums: the user's input string is automatically converted to the corresponding enum case, and for an invalid value, you get a clear error listing all supported values.

`CommandTester` is fully compatible with all these new patterns, so commands remain straightforward to test.
The classic `Command` extension approach is not deprecated; both styles coexist.

### DependencyInjection: #[AutowireMethodOf]

With a new `#[AutowireMethodOf]` attribute, you can inject individual methods of a helper class into a controller (or any service) as `\Closure` instances, rather than injecting the whole helper class.

![Controller inject method of slide](./030-a-year-of-symfony-hello-symfony-8/06-controller-inject-method-of.png)

This is an alternative to extending `AbstractController`: instead of inheriting `render()` and `redirectToRoute()` from a parent, you explicitly declare which helper methods the controller needs.
You end up with less coupling to the controller infrastructure, and more expressive dependency declarations.

### Auto-discovering Value Objects

The Dependency Injection container has always scanned the source tree to discover services, but it ignored value objects since they are not meant to be wired as services.
With a new `Definition::addResourceTag()` method, you can register a scan for those classes and attach tags to them.

![Auto-discover value objects slide](./030-a-year-of-symfony-hello-symfony-8/07-autodiscover-value-objects.png)

Right away, maintainers of bundles like Doctrine ORM can use this mechanism to automatically discover Entity classes, without any additional configuration.
As Ryan Weaver commented on the PR: _"I can't wait to see what we do with `#[AppModel]`!! This one seems subtle but we're gonna feel its impact!"_

### Configuration: down to one format

Historically, you could use XML, YAML, or PHP as configuration formats in Symfony.
Nicolas announces that the core team is deliberately consolidating them: XML was deprecated in Symfony 7.4 and removed entirely in 8.0 (with the `ext-xml` requirement potentially following).
YAML remains the default and is used in all Symfony recipes, so it cannot be removed yet.

![Drop XML config slide](./030-a-year-of-symfony-hello-symfony-8/08-drop-xml-config.png)

The core team wants PHP to be the preferred format, for concrete tooling reasons: autocompletion, static analysis, `use` statements, automated patching, and backward-compatibility friendliness.
The fluent config builder classes introduced in Symfony 5.3 have been deprecated: they cannot represent all valid configuration shapes, and they are incompatible with Symfony Flex's automated recipe updates.
Their replacement is YAML-like nested arrays passed to `App::config()`.

![PHP slide](./030-a-year-of-symfony-hello-symfony-8/09-php-config.png)

![YAML-like arrays for config files slide](./030-a-year-of-symfony-hello-symfony-8/10-yaml-like-objects.png)

The canonical shape for every bundle's configuration is documented in a generated `config/reference.php` file, with the array shapes for all installed bundles, which you can use for IDE autocompletion and static analysis.
Nicolas recommends committing this file; you can also add it to the `classmap` in `composer.json` to make the shapes available to static analysers.
For environment-specific configuration, you use a `when@{env}` key inside the array, keeping everything in one file.

![Config reference slide](./030-a-year-of-symfony-hello-symfony-8/11-config-reference.png)

YAML gets improvements too: JSON schemas are now available for services, routes, validation, and serialization configuration files, so you get real-time validation and autocompletion in IDEs that support the `yaml-language-server` schema hint.
An automated [XML-to-PHP conversion tool](https://github.com/GromNaN/symfony-config-xml-to-php/) is available for bundle authors migrating away from XML.

This work is still in progress: as of Symfony 8.0, YAML remains the default, and Flex recipes only exist in YAML, so the core team doesn't recommend the new PHP format for most projects yet.
But they're heading towards a single format, with full tooling support, which should put an end to config format debates.

### Thank you to the community

Nicolas closes by reminding us that all of the features covered in the talk come from contributions from the broader Symfony community: pull requests, reviews, bug reports, documentation, and the countless conversations at conferences and on Slack, where rough ideas turn into shipped features.
