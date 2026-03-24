# PHP without PHP: Make Standalone Binaries from Your Code

> **Talk Abstract**
>
> What if your PHP script became executable, with no dependance on the PHP server,
> or Composer?
>
> We can compile a PHP tool to a static binary, which can be executed anywhere,
> just like a Go or Rust tool.
>
> In this talk we'll see:
>
> - how to build PHP scripts ann libs into static binaries
> - what are the limits (extensions, size, compatibility...)
> - when PHP can replace Bash, Python, Go (concrete examples)
>
> Let's discover a PHP... that installs nowhere.

_Originally in French_
Speaker: Jean-François Lépine
* [Video](https://www.youtube.com/watch?v=gqre9g4XV00)

## Recap

Jean-François Lépine opens with two stories from his career.
About ten years ago he worked in French defense ministry buildings, auditing
systems on air-gapped networks.
To deploy PHP code, he had to hand a USB key to a cleared individual, walk
through an airlock to a separate network, follow an 80-page deployment
document, watch it fail, and start over.
Last year he encountered the same constraints while building a software
application for recycling center access barriers: no internet, mandatory
on-site visits to a factory in Belgium, a heavily restricted environment.
In the decade between the two projects, enough had changed in PHP for him to
take a different approach.

### Why standalone binaries

When you ship PHP software, the problem is the dependency chain.
The target machine might have no network access, or network access through
restrictive proxies.
It might have internet but no rights to install software.
It might have PHP installed but at the wrong version, or with the wrong
extensions, or with the wrong system libraries.

With a standalone binary, you avoid all of that:
you drop one file on the machine and run it.
That's how Go and Rust tools are distributed, and it turns out you can do the
same with PHP.
It helps with cloud deployments too: you spin up a bare OS, copy the binary,
and run PHP without pulling gigabytes of Docker layers.

### A brief history of compiled PHP

Attempts at turning PHP into compiled artifacts go back to the early 2010s.
With HipHop (a few hands in the audience recognized it), PHP was compiled to
C++ or .NET.
Those were transpilers, converting PHP source into another language.
Today, the PHP interpreter itself is embedded in the binary,
so the code runs on the real PHP engine.

### The embed SAPI

To understand how this works it helps to understand what PHP actually is.
PHP is a set of C functions, and the outside world needs a bridge to reach them.

That bridge is the SAPI (Server Application Programming Interface).

CGI, FPM, and the CLI are all SAPIs.
**The one that matters here is the embed SAPI**.

With the embed SAPI, any language that can call C can use PHP directly:
from Go, Rust, or plain C, you can manipulate PHP source, call PHP functions,
and get results back.
That's how PHP can be embedded into a native binary.

### Static PHP CLI and PHP Micro SFX

To get the embed SAPI working, you used to have to download the right PHP
source, the right versions of every dependency, configure the build correctly,
and spend hours debugging compilation errors.

Nowadays, there are two tools to do this for you.

With **Static PHP CLI (SPC)**, created in 2020, all of that complexity is
hidden away.
There's a `doctor` command to check whether the build environment has
everything it needs, and an `--auto-fix` flag to install missing dependencies
automatically.
From there, you download PHP 8.4 source and any required extensions with one
command, and build a statically linked PHP binary with everything included
with another.

With **PHP Micro SFX**, you concatenate a compiled PHP binary and a `.phar`
archive into a single executable.
You get a file that carries its own PHP interpreter alongside the application
code.

Most of what is happening with PHP outside traditional web servers is built
on these two tools, and SPC is used by:
* FrankenPHP in static mode
* Laravel Herd
* NativePHP for mobile

For the recycling center access barrier (his original use case),
Jean-François runs PHP with FrankenPHP.

### The build process

The full process involves a few steps.

First, package the application as a `.phar`.
With Box, you can do it in two lines, from the project directory.

Then, on a machine with SPC set up:

```bash
# download PHP source and selected extensions
spc download php-8.4 --with-extensions=...

# build the micro SFX glue
spc build micro

# combine micro SFX and the .phar into a binary
spc micro:combine app.phar --output=app
```

The resulting binary only runs on the architecture it was built on,
so you need separate builds for Windows, macOS, ARM, or x86.

Jean-François also mentions PHP-Pack, a newer tool he discovered while
preparing the slides.
With it, the entire process takes two lines, and you can build for all target
architectures in a single command.
He has limited experience with it but tested it successfully.

You can also run the binary through UPX to reduce its size further,
but in some cases this causes issues, so test it before using it in production.

### Constraints

Since the binary runs on the real PHP engine, your code behaves the same as
with a regular PHP install, with no emulation.
But there are some constraints to know about.

**FFI is not available.**
Foreign Function Interface calls, which let you invoke C libraries directly
from PHP, do not work in static builds.
For most CLI tooling this is not a problem.

**Binary size.**
A minimal PHP binary with no extensions is around 3 MB.
PHP Matrex with all the extensions Jean-François needed came out at 40 MB.
That is larger than a Go binary but still smaller than asking users to install
PHP, libxml, libu, and everything else.

**Startup time.**
PHP Matrex normally boots in around 40 milliseconds.
The static binary version takes around 80 milliseconds.
There are two reasons: extracting the phar adds overhead at startup, and the
static build is linked against musl libc rather than glibc, which is slower
for some operations.
For a CLI tool where the user is waiting tenths of seconds, this is unlikely
to matter.
For something where 10 milliseconds is significant, it might not be the right
approach.

### Use cases

Jean-François considers this particularly well suited to tooling.
Castor, the Symfony console, Artisan: all of these could be distributed as
prebuilt binaries rather than requiring users to have a working PHP environment.

For web applications, Jean-François recommends using FrankenPHP rather than
building a custom static PHP setup from scratch:
the FrankenPHP maintainers already took care of the complexity,
and people already run it in production.

### A call to contribute

Static PHP CLI has around thirty contributors across five years of existence.
Jean-François considers it the foundation on which the future of PHP outside
the browser is being built, and invites the community to engage with it.
You can help keep the project alive by testing it, adding support for an
extension, or just starring the repository.
