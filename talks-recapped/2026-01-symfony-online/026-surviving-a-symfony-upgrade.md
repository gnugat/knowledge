# Surviving a Symfony Upgrade

> **Talk Abstract**
>
> Symfony is evolving and you may ask yourself whether your application can keep up.
> This presentation aims to show coding techniques and design patterns
> that will make future Symfony upgrades much easier,
> even if we don't know what the future holds!

Speaker: Anna Filina
* [Mastodon profile](https://phpc.social/@afilina)
* [SpeakerDeck slides](https://speakerdeck.com/afilina/surviving-a-symfony-upgrade)

## Recap

Rather than listing specific deprecations, Anna Filina focuses on the methodology and mindset
that decide whether an upgrade takes you ten minutes or several years.
Anna's main point is that you do the upgrade work long before you bump the version number.

### What affects the upgrade effort

The time an upgrade takes is a function of several variables: the gap between the old and new version,
which features were removed or deprecated, how tightly coupled the application is to Symfony internals,
how much automation (tests and tooling) is in place, and how neglected the surrounding environment is.
People often overlook that last one: if you haven't kept PHP itself up to date,
you have to upgrade it along with Symfony, and old infrastructure (TLS versions, server constraints)
can block you too.

Anna gives the example of PHP templates, removed in Symfony 5.
The feature was deprecated in 4.3 with a clear deprecation notice, so developers had roughly six months of warning before 5.0,
and one more month with a follow-up blog post.
For large applications, rewriting all templates is easily a multi-month effort,
so "six to seven months" is not much runway.
So Anna recommends staying plugged in to the Symfony blog and community, to catch those signals as early as possible.
Thanks to Symfony's predictable release cadence (a minor version every six months, a major every two years), you can plan for it.
It is worth appreciating how far the ecosystem has come: with cyclic releases, first-class deprecation notices, and purpose-built tooling, developers get a reliable rhythm that simply didn't exist in earlier PHP frameworks.

### Types of tests and what they catch

For Anna, automated tests are the most reliable way to find upgrade problems early.
No single type of test is better than the others; each has a distinct role, and you need all of them.
Unit tests protect business logic, integration tests validate framework wiring, and application tests confirm observable behaviour.
If you rely on only one of them, upgrades get painful.

![Types of Tests slide](./026-surviving-a-symfony-upgrade/00-types-of-tests.png)

**Unit tests** cover internal logic and all execution paths through mocks,
but they deliberately bypass the framework, so they will not detect that an interface was removed
or a method signature changed on a Symfony class.

**Integration tests** target wiring stability: they boot the actual kernel, load real configuration,
and exercise how your code interacts with Symfony's service container, templating system, or database layer.
In Symfony, there's `KernelTestCase` for exactly this: boot the kernel, fetch a service from the container, call it.
That's where you'll find most upgrade errors, because the way the framework behaves can change.

**Application tests** sit at the HTTP level, exercising the full request lifecycle.
They verify observable behaviour (response codes, response bodies, emails sent, files written)
without caring about internal details.
With them, you can also test multi-step scenarios such as a file upload followed by a form submission.

For console commands, `CommandTester` fills the same role: boot the kernel, wrap the command,
execute it, and assert on the output and exit code.
If you have tests at all three levels, then when you run the test suite after bumping the version,
you immediately see both structural and behavioural regressions.

### Example: Command return types and automation tools

Anna uses the `Command::execute()` return type to show how the Symfony maintainers handle breaking changes over time.
Before Symfony 7, the method had no declared return type, so returning a numeric string or even `null` would work.
In 7.0, a strict `int` return type was enforced.
This was not a surprise: the change was flagged in 4.4 and supported by a tool called `patch-type-declarations`.

With `patch-type-declarations`, the codebase is scanned for `@return` annotations and parent signatures,
and the missing native type declarations can be added automatically to child classes.
When upgrading from a very old version, you effectively get the signatures patched for you.
Note that only the signature gets fixed, not the body of the method.

For structural changes like these, you can use IDE code actions and dedicated refactoring tools.
In most modern IDEs, there's a syntax-aware search-and-replace, working on PHP syntax rather than raw text;
PHPStorm's **"Replace Structurally"** is one example: with it, you can correctly capture complex arguments
(nested parentheses, multi-line expressions, docblock-embedded calls) and rearrange them safely.
With **Rector**, you go further, refactoring PHP code based on configurable rules.
Ready-made rules exist for Symfony and PHP version upgrades,
but you will likely need to write custom ones for application-specific patterns.
It takes time to learn, but with one well-written rule, you can automate weeks of manual work.

Since Symfony 7.3, commands no longer need to extend `Command` at all.
A plain class with `#[AsCommand]` and an `__invoke()` method is sufficient,
with `#[Argument]` and `#[Option]` attributes on the parameters.
In Symfony 7.4, this was extended to the standalone Console component.
You end up with classes that are decoupled from the framework,
easier to unit test, and straightforwardly portable.

### Structural versus semantic BC breaks

Anna draws a useful distinction between two categories of backward-compatibility break.

![Structural Changes slide](./026-surviving-a-symfony-upgrade/01-structural-changes.png)

**Structural changes** are visible in the API: renames, namespace relocations,
configuration format changes, or signature changes where the behaviour stays the same.
They are detectable with static analysis (PHPStan, Psalm, IDE inspections)
and often fixable with automation (`patch-type-declarations`, Rector, SSR in PHPStorm).

**Semantic changes** are subtler: the signature stays the same but the behaviour changes,
or a new validation rejects input that was previously accepted,
or events fire in a different order.
A concrete example from the talk: `Request::query->get()` in Symfony 5 accepted an array as the default value
(thanks to PHP's type juggling); in Symfony 6, it gets rejected by a new validation.
Another: `checkIp4` in 5.3 returned a string when it should have returned a bool,
with potential security implications for code that tested `if (!is_string($result))`.
Semantic breaks are detectable at runtime with a solid test suite,
but they are difficult to fix automatically because the tool cannot infer the developer's original intent.

Symfony's backward compatibility promise is directly relevant here:
interfaces are guaranteed stable across minor versions unless marked experimental or internal,
or unless a security fix requires otherwise.
So when you inject interfaces rather than concrete classes, you follow a design best practice,
and you also reduce upgrade risks.

### The winning combination

![Winning Combination slide](./026-surviving-a-symfony-upgrade/02-winning-combination.png)

Anna closes with a checklist.
**Automate tests** across all three levels: unit, integration, and application.
**Use static analysis**: PHPStan, Psalm, or even your IDE's built-in inspections.
**Keep up with deprecations**: log them, read them, and address them incrementally on each minor version
rather than accumulating them until a major upgrade forces a reckoning.
**Limit inheritance**: implement interfaces, favour composition, and inject interfaces rather than concrete classes.
**Upgrade everything**: PHP, infrastructure (server, TLS), and other dependencies alongside Symfony.
When you fall behind on all fronts at once, a version bump turns into a multi-year project.

Anna recommends spreading the effort continuously, rather than batching it into a big-bang upgrade:
if you address each deprecation notice as it appears, each new major version is only a small step.
