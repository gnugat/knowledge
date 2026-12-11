# Symfony Deprecations: From Anxiety to Opportunity

> **Talk Abstract**
>
> Deprecation messages are piling up little by little in your logs, and the
> prospect of each major version worries you?
>
> What if deprecations were not a drag, but rather a strength for your code?
>
> In this talk, we will discover how Symfony handles deprecations with
> elegance, to prepare you gently for each new major version, without stress
> or panic.
>
> Thanks to a rigorous process and well-designed tools, you will learn to:
>
> - detect and understand the deprecations that concern your project,
> - set up a progressive and controlled migration strategy,
> - use the tools Symfony provides to anticipate breaking changes,
> - take advantage of deprecations as a lever to improve the quality and
>   longevity of your code.
>
> We will also dive into concrete examples of migration between two major
> versions, to show that upgrading is less a leap into the void than a marked
> path.
>
> The goal? To get you to adopt a calm and proactive approach to deprecations,
> so that each new Symfony version is an opportunity for growth, and not a
> source of anxiety.

_Originally in French_
Speaker: Mathias Arlaud (matarld)
* [Video](https://www.youtube.com/watch?v=7qG03GHRSNU)
* [Talk page](https://afup.org/talks/5370-depreciations-symfony-de-l-angoisse-a-l-opportunite)
* [🐙 github](https://github.com/mtarld)
* [Twitter/X profile](https://twitter.com/matarld)

## TL;DR

To keep up with Symfony deprecations,
upgrade to each new minor version as soon as it's out
(the Symfony team releases two per year, at dates known in advance),
then find and fix the deprecations your code triggers.

### Finding them with PHPStan

PHPStan detects what's marked `@deprecated` in PHPdoc,
so it misses deprecated arguments, config values and YAML tags:

```console
composer require --dev phpstan/phpstan-deprecation-rules
```

```yaml
# phpstan.neon
includes:
    - vendor/phpstan/phpstan-deprecation-rules/rules.neon
```

(PHPStan isn't from the talk: Mathias only mentions it as a future possibility, see
[phpstan-deprecation-rules](https://github.com/phpstan/phpstan-deprecation-rules).)

### Finding them with tests

With PHPUnit (10 and later), make your test suite fail on deprecations,
to catch every kind of deprecation in the code your tests run:

```console
vendor/bin/phpunit --fail-on-deprecation
```

You can ignore some kinds of deprecations, using attributes on the
`<source>` element of `phpunit.xml`:

* `ignoreSelfDeprecations`: your code calling your own deprecated code
* `ignoreDirectDeprecations`: your code calling deprecated code
  from your dependencies
* `ignoreIndirectDeprecations`: your dependencies calling deprecated code

On a legacy project, run
`vendor/bin/phpunit --generate-baseline .phpunit/baseline.xml` once,
so that only new deprecations get reported,
and you can fix the old ones at your own pace:

```xml
<source baseline=".phpunit/baseline.xml" ignoreIndirectDeprecations="true">
    <include>
        <directory>src</directory>
    </include>
</source>
```

(These PHPUnit options aren't from the talk:
see [PHPUnit's error handling documentation](https://docs.phpunit.de/en/12.5/error-handling.html).)

### Finding them in the logs

A deprecation is only triggered when the deprecated code runs,
so your tests only catch deprecations in the code they cover.

To catch the rest (while you click around in dev, or in staging),
send deprecation logs to their own file, by excluding the `deprecation`
channel from your main Monolog handler, and adding a handler for it:

```yaml
monolog:
    handlers:
        main:
            # ...
            channels: ["!deprecation"]
        deprecation:
            type: stream
            path: "%kernel.logs_dir%/deprecations.log"
            channels: ["deprecation"]
```

### Fixing them

Read the `UPGRADE-X.Y.md` file of each version you went through:
you'll find what's deprecated, what to use instead, and often before and after examples.

To find which part of your code triggers a deprecation,
click "Show trace" next to it in the profiler's logger panel.

### Keeping them out

Run PHPStan and the test suite in your CI, to block merges that add deprecations.

When the next major version comes out, you'll have no deprecations left to fix,
and you can upgrade right away:
Symfony 8.0 is Symfony 7.4 with the deprecated code removed.

## Recap

Mathias is a PHP developer from Lyon, member of the Symfony Core Team,
and co-founder of Bakslash with Robin Chalas (another Core Team member),
where they do consulting, architecture studies and training around Symfony
and API Platform.

He also gave an English version of this talk, aimed at Sylius developers.
Where it adds something, it's mentioned below.

The code samples are reconstructed from what Mathias describes and from
Symfony's code: they aren't copied from his slides.

### The laundry demon

Mathias starts with laundry
(after watching a handful of his talks, I can say that he loves his metaphors ^^).

You put dirty clothes in the washing machine, take them out clean,
and put them on the drying rack.

Then there's dirty laundry again (possibly taken from the drying rack),
so you start another load.

But part of the previous load is still on the rack,
so you put the new laundry on top of it.

Wet clothes make the dry ones damp, there's no more space,
clothes fall on the floor, and you can't tell what's clean from what was just washed.

He admits that this is him most of the time.

According to Mathias, deprecations pile up in your code the same way:
a few at a time, and while you think one or two is fine,
you quickly get overwhelmed.

If you don't deal with them regularly, it turns into chaos.

### What is a deprecation?

Mathias asks the audience whether a deprecation is:

* a bug
* a feature
* an option

In Symfony, contributions are categorized as minor, bug fix, or feature,
and introducing a deprecation counts as a feature, as it's usually linked to
the arrival of a new one.

It's also a letter sent by the maintainers to the developers using Symfony:
"we won't break anything right away, but it's coming, so get ready".

The goal is to give you a clear and early signal, so you can make your code
evolve, so that later on Symfony itself can evolve.

### Why deprecate?

Deprecations are constraining for everyone,
so Mathias gives an example of why it's worth it.

With the PropertyInfo component, here's how types used to be represented:

```php
use Symfony\Component\PropertyInfo\Type;

// int
[new Type(Type::BUILTIN_TYPE_INT)];

// list<bool>
[new Type(
    Type::BUILTIN_TYPE_ARRAY,
    collection: true,
    collectionKeyType: new Type(Type::BUILTIN_TYPE_INT),
    collectionValueType: new Type(Type::BUILTIN_TYPE_BOOL),
)];

// int|string
[new Type(Type::BUILTIN_TYPE_INT), new Type(Type::BUILTIN_TYPE_STRING)];

// A&B
[new Type(Type::BUILTIN_TYPE_OBJECT, class: A::class), new Type(Type::BUILTIN_TYPE_OBJECT, class: B::class)];
```

It works, but it's heavy and verbose.

And if you look closely at the union and the intersection,
they're written exactly the same way, so you can't tell them apart.

Mathias points out that the PropertyInfo component was released before PHP had intersection types.

That's what motivated the creation of the TypeInfo component:

```php
use Symfony\Component\TypeInfo\Type;

Type::int();
Type::list(Type::bool());
Type::union(Type::int(), Type::string());
Type::intersection(Type::object(A::class), Type::object(B::class));
```

With TypeInfo, the code is shorter, and you can tell a union from an intersection.

By deprecating PropertyInfo's `Type` class, maintainers ask you to move
your code from PropertyInfo to TypeInfo, without breaking it right away,
and while explaining how to migrate.

### How a deprecation shows up

A deprecation shows up as a log, an explicit signal that something in your
code has to change.

For example, in the log message you read that the `Type` class of
PropertyInfo is deprecated, and that you should use TypeInfo's instead.

If you don't deal with them, these log messages pile up.

In the Symfony profiler, you can see the deprecations in the logger panel.

When you click "Show trace", you see where the deprecation was triggered,
so you can find the part of your code that's affected,
without digging through the log files.

### Under the hood

If you open PropertyInfo's `Type` class in the `vendor` folder,
there's a call above the class declaration:

```php
trigger_deprecation(
    'symfony/property-info',
    '7.3',
    'The "%s" class is deprecated. Use "%s" from the "symfony/type-info" component instead.',
    Type::class,
    \Symfony\Component\TypeInfo\Type::class,
);
```

It takes the package name, the version that introduced the deprecation, and a message.

Every time the code execution goes through there,
you get a warning that this piece of code will change in a future version.

The `trigger_deprecation()` function comes from the
`symfony/deprecation-contracts` package,
and it's just a nice wrapper around PHP's native `trigger_error()`,
with PHP's native `E_USER_DEPRECATED` level:

```php
function trigger_deprecation(string $package, string $version, string $message, mixed ...$args): void
{
    @trigger_error(
        ($package || $version ? "Since $package $version: " : '')
            .($args ? vsprintf($message, $args) : $message),
        \E_USER_DEPRECATED,
    );
}
```

Mathias describes it as giving birth to a little creature.

The creature doesn't stay hidden: it climbs up the call stack,
all the way to the top of the application,
where the error handler is waiting for it.

Mathias calls the error handler the guardian of deprecations:
it catches them so they don't get lost or break the application.

In a very simplified version, the `ErrorHandler` class of Symfony registers
a custom handler with PHP's `set_error_handler()`,
catches `E_USER_DEPRECATED` errors,
converts them into a `SilencedErrorContext`
(a cryptic name, Mathias admits),
stores them, and logs them with a dedicated deprecation logger,
so they can be used elsewhere.

### Fixing deprecations

To make a deprecation disappear, read the `UPGRADE-X.Y.md` files that come
with each Symfony version.

In them, you'll find everything that's deprecated, what to use instead,
and quite often before and after examples.

They're the official migration guide: if you go through them one after the
other (7.1, 7.2, 7.3, 7.4), you know what to change to get your code up to
date.

For example, `UPGRADE-7.2.md` says that the `!tagged` YAML tag is deprecated
in favour of `!tagged_iterator`:

```yaml
# Before
arguments: [!tagged app.handler]

# After
arguments: [!tagged_iterator app.handler]
```

Once you've replaced one with the other, the deprecation goes away.

### Dealing with many deprecations

Unless you're writing a Hello World, there's never just one deprecation,
so Mathias suggests an organized approach.

First, isolate them: redirect the deprecation logs into their own file,
so they don't add noise to your application logs,
and so you have them all in one place.

Symfony's ErrorHandler logs deprecations in the `deprecation` channel,
so with Monolog you can exclude that channel from the main handler,
and create another handler that only takes that channel:

```yaml
monolog:
    handlers:
        main:
            type: stream
            path: "%kernel.logs_dir%/%kernel.environment%.log"
            channels: ["!deprecation"]
        deprecation:
            type: stream
            path: "%kernel.logs_dir%/deprecations.log"
            channels: ["deprecation"]
```

Then, drink a few coffees, go through the `UPGRADE` files,
and apply the required changes.

It can be tedious, but on the contributor side,
the changes are designed to be as simple as possible for you.

Once that's done, Mathias jokes that your drying rack is empty,
and you can invite friends over again.

### Making sure you got them all

To check that you haven't forgotten any,
you can use the application intensively: click everywhere,
run every feature (in the English version, Mathias adds: as an administrator,
as a regular user, logged out, etc),
and then check that the deprecation log file is empty:

```console
test $(wc -l < var/log/deprecations.log) -eq 0
```

But manual testing is tiring, and it isn't reliable:
when you're tired, you take shortcuts and forget things,
especially on a Friday evening.

### Letting robots do it

Mathias's solution is to let a robot do it: PHPUnit, and its sidekick, the PHPUnit Bridge.

He hopes everyone has automated tests,
and adds that if people are tired of raising their hand when he asks who doesn't,
they only need to write tests (lmao).

The PHPUnit Bridge is a Symfony package that improves PHPUnit
(DNS mocking, clock mocking, etc), including for deprecations:
it comes with its own `DeprecationErrorHandler`,
which catches and stores deprecations while the tests run.

With the `SYMFONY_DEPRECATIONS_HELPER` environment variable,
you can make the test suite fail when there are more deprecations than you allow:

```console
SYMFONY_DEPRECATIONS_HELPER='max[direct]=0' vendor/bin/simple-phpunit
```

There are three kinds of deprecations:

* `direct`: deprecations triggered by your code,
  for example when you call a deprecated Symfony function.
  These are the ones you deal with day to day.
* `self`: deprecations both triggered and created by your code,
  when you call `trigger_deprecation()` yourself somewhere in your code
  and use that deprecated code elsewhere.
* `indirect`: deprecations triggered by your dependencies, in `vendor`.
  There's not much you can do here,
  except upgrade the package and hope it's no longer deprecated.

Mathias compares the number to the size of your laundry basket.

You can mix them, for example allowing no `self` deprecations,
10 `direct` ones and 100 `indirect` ones,
to prioritize the fixes as you see fit:

```console
SYMFONY_DEPRECATIONS_HELPER='max[self]=0&max[direct]=10&max[indirect]=100'
```

In recent versions of PHPUnit, deprecations are handled natively, which Mathias finds funny:
the PHPUnit Bridge is kind of deprecating itself (such recursif).

You can run:

```console
vendor/bin/phpunit --fail-on-deprecation
```

While preparing the talk, Mathias thought you'd lose the self, direct and indirect granularity.

Antoine and Nicolas told him to RTFM: it's possible, though a bit hidden.

(In the English version, he says that you lose it, and that the feature is
still new, so it's worth keeping an eye on.)

### In the CI

The last step Mathias suggests is to automate it in the CI.

With a deprecation free test job, you can block merges when there are deprecations.

You could go further and call a webhook that creates a Jira ticket asking for these deprecations to be dealt with.

### Static analysis?

Deprecations are triggered at runtime:
they're only created, and so only detectable,
when `trigger_deprecation()` is actually called.

Without tests that run that code, you'll only find these deprecations in production,
which is why Mathias insists on test coverage and automated tests.

But 100% test coverage is hard to reach,
and even harder when it needs to actually be useful,
so it's hard to be sure everything has been dealt with.

Mathias wonders: what if we could detect deprecations without running the code?

With a PHPStan extension,
you could statically look for code paths that lead to a `trigger_deprecation()` call,
to complement the tests and logs strategy.

There are a few blockers, otherwise he'd have announced it,
but he's working on it, and welcomes help.

(isn't that what https://github.com/phpstan/phpstan-deprecation-rules does?)

### Semantic versioning and the BC promise

To organize so that deprecations never become a nightmare,
Mathias explains the two pillars at the core of Symfony:
semantic versioning, and the Backward Compatibility (BC) promise.

With semantic versioning, the three numbers of a version like 7.3.4 each have a role:

* Z is the patch version: when it increases,
  the new code only contains bug fixes
* Y is the minor version: when it increases (e.g. from 7.3 to 7.4),
  the new code contains new features, without breaking compatibility
* X is the major version: when it increases (e.g. from 7 to 8),
  maintainers allow themselves to break compatibility,
  so code that works with 7 won't necessarily work with 8,
  especially if you've ignored deprecations

In the BC promise, Symfony maintainers describe how you can use Symfony's
code without it breaking from one minor version to another.

In the documentation, there are tables that say, for example,
that if you create an instance of a Symfony class, extend it,
or access its public properties, nothing will break.

But if you do dark magic, like accessing a private property through reflection,
maintainers can remove that property or change it as they like.

Mathias strongly encourages reading that documentation,
since that's where you learn whether your code will keep working when you upgrade.

In the English version,
he adds that the Sylius team recently decided to follow the same principles,
with its own BC promise that inherits from Symfony's and adds a few rules specific to Sylius
(for example, methods can be added to model interfaces, which Symfony's BC promise forbids).

### The continuous upgrade path

Part of the BC promise is the continuous upgrade path:
the way Symfony maintainers let you move from one version to another smoothly.

Mathias compares it to road signs: you'd rather read "exit in 500 m" than "exit now".

The rule maintainers follow is that nothing changes without being announced first.

### A true story

In Symfony 6.1, Mathias introduced serializer profiling.

For that, he needed to see what happens in normalizers.

He assumed everyone injected `NormalizerInterface`,
as recommended by object-oriented principles (always inject the highest abstraction),
so he could decorate normalizers with a `TraceableNormalizer`,
which implements `NormalizerInterface`, starts a timer,
calls the decorated normalizer, stops the timer, and stores the result.

After the release, he got a private message from Fabien Potencier and Nicolas Grekas: "everything is broken".

Mathias says nobody wants to receive this kind of message on a beautiful morning.

While trying to understand what happened,
Nicolas told him something that stuck with him: "it's a jungle out there".

Developers use the framework in every possible way, including the most unexpected, and they're right to.

When you work on an open source project, you need to think of everything,
because someone will do something crazy.

What happened is that developers who needed the `ObjectNormalizer`
specifically injected the `ObjectNormalizer` class directly,
instead of injecting the interface and wiring the service explicitly.
So when the `ObjectNormalizer` got replaced by the `TraceableNormalizer`,
they got a type error.

To fix it quickly, a `collect_serializer_data` feature flag was introduced,
`false` by default, so the feature was disabled for every application:
the problem was swept under the rug.

The documentation explained that you could set it to `true` if your code
followed object-oriented principles and you wanted serializer profiling.

The Symfony Flex recipes were also updated so that the flag is `true` in new projects,
which start on the right track.

Then a lot of time passed (Mathias admits he forgot about it),
which gave developers time to upgrade their code progressively.

In Symfony 7.3, setting the flag to `false` was deprecated.

Developers have to set it to `true`, so their injections break,
so they have to fix them before upgrading to 8.0.

In 8.0, the flag is guaranteed to be `true`, and all injections correct.

So in 8.1, the flag is useless and can be deprecated,
and in 9.0, it can finally be removed,
leaving projects and injections the way Mathias imagined from the start.

Apart from the short breakage in 6.1, no project will have been broken.

Even accounting for him forgetting about it,
it took five and a half years to go from 6.1 to 9.0.

Mathias says that changing a feature in Symfony can take that long,
because maintainers want upgrades to stay smooth for developers.

### Fix them as they come

The Symfony team releases two minor versions per year, and a major version
every two years, at dates known in advance, so you can anticipate.

(In the English version, Mathias says that the Sylius team releases two to four
minor versions per year, and a major one every two years.)

Mathias's best practice, which he asks you to push to your project managers
and lead developers, is to fix deprecations as soon as they appear.

What he usually recommends is to upgrade as soon as a new minor version is
out, and deal with its deprecations right away,
like emptying the drying rack before starting the next load.

Then when the next major version comes out, there's nothing left to do,
because the code was updated a little at a time.

He compares it to paying your taxes monthly instead of all at once:
you pay the same amount, it just hurts less.

He then asks the audience what the difference is between Symfony 7.4 and 8.0,
and they answer that there's almost none.

Symfony 8.0 is Symfony 7.4, where everything announced has been applied:
deprecated code removed, methods renamed, and so on.

That's why they're released at the same time.

### Under the hood of the BC promise

In the last part, his favourite, Mathias looks at how maintainers keep the BC promise.

He wants you to learn techniques that can be useful in your own projects,
especially when you have several packages in your project or company
(and if you want to become a contributor, help is welcome).

Maintainers have to make old code and new code work at the same time,
while providing a continuous upgrade path,
and Mathias compares them to a pig slowly balancing between the two.

He estimates this takes a bit more than 60% of his work.

He shows three simplified techniques
(Symfony sometimes uses more complex mechanisms, but these work too).

#### Removing an argument

Going from `doSomething($foo, $bar)` in 7.2 to `doSomething($foo)`:

```php
// 7.2
public function doSomething(string $foo, string $bar): void
{
}

// 7.3
public function doSomething(string $foo, ?string $bar = null): void
{
    if (2 === \func_num_args()) {
        trigger_deprecation('acme/package', '7.3', 'Passing the "$bar" argument to "%s()" is deprecated, it will be removed in 8.0.', __METHOD__);
    }

    // The rest of the method no longer uses $bar
}

// 8.0
public function doSomething(string $foo): void
{
}
```

In 7.3, `$bar` becomes nullable and optional, so you don't have to pass it anymore.

With `func_num_args()`, the method counts the arguments it received:
if there are two, `$bar` was passed, and a deprecation is triggered.

In 8.0, since everyone who fixed their deprecations only passes `$foo`, `$bar` can be removed.

#### Adding an argument

Now say it was a mistake, and `$bar` is wanted back:
going from `doSomething($foo)` in 7.3 to `doSomething($foo, $bar)`.

This relies on something a bit odd:
PHP doesn't care if you pass two arguments to a function that only expects one,
it just ignores the extra one.

With `func_get_args()`, you can still retrieve every argument that was passed,
even those that aren't in the signature:

```php
// 7.4
/**
 * @param string $bar
 */
public function doSomething(string $foo /* , string $bar */): void
{
    $bar = \func_get_args()[1] ?? null;
    if (null === $bar) {
        trigger_deprecation('acme/package', '7.4', 'Not passing the "$bar" argument to "%s()" is deprecated, it will be required in 8.0.', __METHOD__);
    }
}

// 8.0
public function doSomething(string $foo, string $bar): void
{
}
```

The PHPDoc is there to help IDEs.

In 8.0, since all calls pass two arguments, `$bar` goes back in the signature.

#### Changing a return type

Going from `doSomething(): array` to `doSomething(): ValueObject` is more complicated:

```php
// 7.4
/**
 * @deprecated since 7.4, use doSomethingBis() instead
 */
public function doSomething(): array
{
    trigger_deprecation('acme/package', '7.4', 'The "%s()" method is deprecated, use "doSomethingBis()" instead.', __METHOD__);

    return $this->doSomethingBis()->toArray();
}

public function doSomethingBis(): ValueObject
{
    // The logic, moved from doSomething()
}

// 8.0: doSomething() is removed
public function doSomethingBis(): ValueObject
{
}

// 8.1
public function doSomething(): ValueObject
{
    // The logic, moved back from doSomethingBis()
}

/**
 * @deprecated since 8.1, use doSomething() instead
 */
public function doSomethingBis(): ValueObject
{
    trigger_deprecation('acme/package', '8.1', 'The "%s()" method is deprecated, use "doSomething()" instead.', __METHOD__);

    return $this->doSomething();
}

// 9.0: doSomethingBis() is removed
public function doSomething(): ValueObject
{
}
```

In 7.4, a new `doSomethingBis()` method is created with the right return type,
and `doSomething()` is deprecated in its favour.

The logic moves to `doSomethingBis()` so that it lives in one place,
and `doSomething()` calls it and converts the value object to an array.

In 8.0, everyone uses `doSomethingBis()`, so `doSomething()` can be removed.

At that point, the method has the right return type, under a temporary name.

In 8.1, `doSomething()` is reintroduced with the right return type,
`doSomethingBis()` is deprecated in its favour,
the logic moves back to `doSomething()`,
and `doSomethingBis()` calls it.

In 9.0, nobody uses `doSomethingBis()` anymore, so it can be removed.

If you follow Symfony's release cycle, changing that signature took two and a half years.

Mathias says you need a good reason in your context before changing a return type,
and that maintainers sometimes give up on a feature because the upgrade path would be too complicated.

### Conclusion

Mathias wants you to remember that deprecations are love letters sent by maintainers,
to help you improve your code.

If you deal with them diligently, you'll find major upgrades easy and safe.

On many of the projects Mathias works on, a major upgrade is now just
another step in the project's life, and nobody treats it as an event anymore.

To get there, he recommends a dedicated deprecation log, automated tests, a CI, and maybe one day PHPStan.

He also asks you to make deprecation management a central part of your development cycle:
according to him, if you don't, you end up with legacy code.

And if you have several packages,
you can take inspiration from the techniques above to make your code evolve as smoothly as possible.
