# Web-less Console: Standalone Apps in Symfony 8.2

> **Talk Abstract**
>
> The Console component runs almost everywhere PHP does: Composer, PHPStan, most
> frameworks and CMSes, and your own applications.
> Until recently, using it outside the full-stack framework meant giving up
> dependency injection and lazy services, or dragging the entire HTTP layer into a
> tool that never serves a single request.
>
> Symfony 7.3 redesigned commands to be simpler, more powerful and more
> expressive.
> Symfony 8.2 goes further with a DI-powered, HTTP-less foundation: a real
> container, real service wiring, no web stack anywhere in sight.
>
> Come see what modern Symfony commands look like today, and how standalone CLI
> applications finally become first-class citizens of the framework.

Speaker: Robin Chalas (chalasr)
* [Slides](https://speakerdeck.com/chalasr/web-less-console)
* [🐙 github](https://github.com/chalasr)
* [🦣 mastodon](https://phpc.social/@chalasr)

## Recap

Standalone CLI apps with a developer experience similar to controllers,
but without any dependency on the HttpKernel.

![Shameless selfie](./002-web-less-console-standalone-apps-in-symfony-8-2/00-selfie.jpg "Shameless selfie")

*Shameless selfie*

### From 7.3 to 8.2

If you use PHP CLI tools, you might be using the Console component.
chalasr took us on a cool walk through all the improvements made to it:

* Symfony 7.3: invokable commands
* Symfony 7.4: backed enums as arguments and options
* Symfony 8.1: argument resolvers, just like controllers

The code samples below come from the "New in Symfony" articles on the
Symfony blog, linked in each section.

### Symfony 7.3: invokable commands

This is the classic way to write a Symfony command:

```php
#[AsCommand(name: 'app:create-user')]
class CreateUserCommand extends Command
{
    protected function configure(): void
    {
        $this->addArgument('name', InputArgument::REQUIRED);
        $this->addOption('activate', null, InputOption::VALUE_NONE);
    }

    public function execute(InputInterface $input, OutputInterface $output): int
    {
        $name = $input->getArgument('name');
        $activate = (bool) $input->getOption('activate');

        // ...

        return Command::SUCCESS;
    }
}
```

In Symfony 7.3, invokable commands were re-introduced:
no more extending `Command`, no more `configure()`,
arguments and options are declared with attributes
and received directly as parameters:

```php
#[AsCommand(name: 'app:create-user')]
class CreateUserCommand
{
    public function __invoke(
        SymfonyStyle $io,
        #[Argument] string $name,
        #[Option] bool $activate = false,
    ): int {
        // ...

        return Command::SUCCESS;
    }
}
```

See [New in Symfony 7.3: Invokable Commands and Input Attributes](https://symfony.com/blog/new-in-symfony-7-3-invokable-commands-and-input-attributes).

### Symfony 7.4: backed enums and input DTOs

Arguments and options can be typed as backed enums,
and invalid values fail with a message listing the supported ones:

```php
enum CloudRegion: string
{
    case East = 'east';
    case West = 'west';
}

#[AsCommand('app:add-server')]
class AddServerCommand
{
    public function __invoke(#[Argument] CloudRegion $region): int
    {
        // ...
    }
}
```

```console
$ php bin/console app:add-server east-1
The value "east-1" is not valid for the "region" argument.
Supported values are "east", "west".
```

When `__invoke()` gets crowded, use `#[MapInput]` to move the arguments and options
to a DTO, and `#[Ask]` to prompt for missing values:

```php
class AddServerInput
{
    #[Argument, Ask('Enter the cloud region name')]
    public CloudRegion $region;

    #[Option]
    public ?ServerSize $size = null;
}

#[AsCommand('app:add-server')]
class AddServerCommand
{
    public function __invoke(#[MapInput] AddServerInput $server): int
    {
        // use $server->region and $server->size
    }
}
```

See [New in Symfony 7.4: Improved Invokable Commands](https://symfony.com/blog/new-in-symfony-7-4-improved-invokable-commands).

### Symfony 8.1: argument resolvers

The same mechanism as controller argument resolvers, applied to commands:
raw CLI values become application objects,
and services can be injected straight into `__invoke()`:

```php
#[AsCommand(name: 'app:report:generate')]
final class GenerateReportCommand
{
    public function __invoke(
        ReportGenerator $reports,

        // resolves the entity by its primary key
        #[Argument, MapEntity]
        User $user,

        #[Option, MapDateTime(format: 'Y-m-d')]
        \DateTimeInterface $date,
    ): int {
        // ...
    }
}
```

```console
$ php bin/console app:report:generate 42 --date=2026-05-08
```

Built-in resolvers also cover backed enums, UUIDs and ULIDs,
and `#[Autowire]` and `#[Target]` work just like in controllers.

See [New in Symfony 8.1: Console Argument Resolvers](https://symfony.com/blog/new-in-symfony-8-1-console-argument-resolvers).

In Symfony 8.1, you can also group related commands in a single class,
with `#[AsCommand]` on each method, sharing the same constructor:
see [New in Symfony 8.1: Method-Based Commands](https://symfony.com/blog/new-in-symfony-8-1-method-based-commands).

### From `bin/console` to your command

Going from typing `bin/console` to running your command,
here's the chain of calls:

1. Runtime: `Kernel::boot()`
2. `Application::run()`
3. `ContainerCommandLoader`
4. `InvokableCommand::__invoke()`
5. `ArgumentResolver::getArguments()`
6. `TalkValueResolver::resolve()`
7. `MyCommand::__invoke()`

![From typing "bin/console" to your command, here's the chain of calls: Runtime: Kernel::boot(), Application::run(), ContainerCommandLoader, InvokableCommand::__invoke(), ArgumentResolver::getArguments(), TalkValueResolver::resolve(), MyCommand::__invoke()](./002-web-less-console-standalone-apps-in-symfony-8-2/01-call-chain.jpg "From typing \"bin/console\" to your command, here's the chain of calls: Runtime: Kernel::boot(), Application::run(), ContainerCommandLoader, InvokableCommand::__invoke(), ArgumentResolver::getArguments(), TalkValueResolver::resolve(), MyCommand::__invoke()")

*From typing "bin/console" to your command, here's the chain of calls: Runtime: Kernel::boot(), Application::run(), ContainerCommandLoader, InvokableCommand::\_\_invoke(), ArgumentResolver::getArguments(), TalkValueResolver::resolve(), MyCommand::\_\_invoke()*

### ConsoleBundle

Before Symfony 8.1, if you used FrameworkBundle or the Kernel
to get the DependencyInjection container in a standalone CLI project,
you also had to drag along HttpKernel and HttpFoundation.
Now there's a ConsoleBundle, with which you get all the good stuff
(lazy loading, argument resolvers, command discovery, autowiring, autoconfigure)
without the HTTP bloat.

The kernel and bundle infrastructure moved to the DependencyInjection
component, so a headless kernel extends `AbstractKernel`
and uses `KernelTrait` (the HTTP-less sibling of `MicroKernelTrait`):

```php
// src/Kernel.php
namespace App;

use Symfony\Component\DependencyInjection\Kernel\AbstractKernel;
use Symfony\Component\DependencyInjection\Kernel\KernelTrait;

class Kernel extends AbstractKernel
{
    use KernelTrait;
}
```

And a minimal console app only needs to register `ConsoleBundle`
(`ServicesBundle`, with the event dispatcher, filesystem, clock, etc,
is loaded automatically as a dependency, thanks to `#[RequiredBundle]`):

```php
// config/bundles.php
return [
    Symfony\Component\Console\ConsoleBundle::class => ['all' => true],
];
```

See [New in Symfony 8.1: HTTP-Less Symfony Applications](https://symfony.com/blog/new-in-symfony-8-1-http-less-symfony-applications).

![Before Symfony 8.1, if you used FrameworkBundle or the Kernel to get the DependencyInjection container in your standalone CLI project, you'd also drag along HttpKernel and HttpFoundation. Now, there's a ConsoleBundle, with which you get all the good stuff (lazy loading, argument resolver, command discovery, autowiring, autoconfigure), without the HTTP bloat.](./002-web-less-console-standalone-apps-in-symfony-8-2/02-bundle.jpg "Before Symfony 8.1, if you used FrameworkBundle or the Kernel to get the DependencyInjection container in your standalone CLI project, you'd also drag along HttpKernel and HttpFoundation. Now, there's a ConsoleBundle, with which you get all the good stuff (lazy loading, argument resolver, command discovery, autowiring, autoconfigure), without the HTTP bloat.")

*Before Symfony 8.1, if you used FrameworkBundle or the Kernel to get the DependencyInjection container in your standalone CLI project, you'd also drag along HttpKernel and HttpFoundation. Now, there's a ConsoleBundle, with which you get all the good stuff (lazy loading, argument resolver, command discovery, autowiring, autoconfigure), without the HTTP bloat.*

### Bonus: files in your CLI

You can now drag and drop many files into your CLI 🤯

In Symfony 8.1, chalasr contributed file input to the question helper:
type a parameter as `InputFile` with `#[Ask]`, and users can paste an image
from their clipboard (in terminals that support it, like Ghostty, iTerm2,
Kitty or WezTerm) or fall back to entering a path:

```php
#[AsCommand('app:analyze')]
class AnalyzeCommand
{
    public function __invoke(
        #[Argument, Ask('Provide an image (paste it or enter a path):')]
        InputFile $image,
    ): int {
        // $image comes from a pasted image or a file path
    }
}
```

See [New in Symfony 8.1: Improved Console Input](https://symfony.com/blog/new-in-symfony-8-1-improved-console-input).

### And in Symfony 8.2

There's more in Symfony 8.2:

* sub-commands separated by spaces, like `docker compose up`,
  where each level parses its own options:
  [New in Symfony 8.2: Console sub-commands](https://symfony.com/blog/new-in-symfony-8-2-console-sub-commands)

  ```console
  $ php bin/console tenant --name=acme users import customers.csv --dry-run
  ```

* lists of backed enums in arguments and options (`TicketStatus ...$status`),
  plus hidden and deprecated options:
  [New in Symfony 8.2: Console improvements](https://symfony.com/blog/new-in-symfony-8-2-console-improvements)
* each component now comes with its own bundle (29 new ones):
  [New in Symfony 8.2: One Bundle per Component](https://symfony.com/blog/new-in-symfony-8-2-one-bundle-per-component).
  As nicolasgrekas put it in the comments, a console app can now use
  `ConsoleBundle` with, say, `WorkflowBundle`, without FrameworkBundle
