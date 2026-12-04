# Calling the Symfony Container from Legacy Code

> **Talk Abstract**
>
> Migrating legacy PHP to Symfony stalls on shared resources.
> The database, the session, the mailer all exist twice, and duplicating that code
> is the cheap answer nobody wants to maintain.
> Calling into Symfony from outside the framework looks impossible, but it isn't.
> This talk shows how to boot the container from legacy code and get full
> dependency injection on both sides of the migration, with the trade-offs and the
> sharp edges spelled out.
> Assumes familiarity with Symfony's DI configuration.

Speaker: Rachelle Scheijen (youconix)
* [Slides](http://youconix.nl/calling_the_symfony_container_from_legacy_code.odp)
* [🐙 github](https://github.com/rachelle-scheijen)

## Recap

If like me you're maintaining an eXtreme Legacy application,
this talk is for you!
youconix covered more than just calling the container,
and also showed how to use the Symfony request life cycle inside a legacy application.

### Not usable from the outside

Using the Symfony container inside a legacy application
isn't as straightforward as it seems:
it's not usable "from the outside" as is,
the kernel was not designed to be called "from the outside",
and by default, the router gets loaded
(which you might not want if the legacy app already does the routing).

![Using the Symfony container inside a legacy application isn't as straightforward as it seems: it's not usable "from the outside" as is, the kernel was not designed to be called "from the outside" and by default the router gets loaded (which you might not want if you do the routing already).](./031-calling-the-symfony-container-from-legacy-code/01-container.jpg "Using the Symfony container inside a legacy application isn't as straightforward as it seems: it's not usable \"from the outside\" as is, the kernel was not designed to be called \"from the outside\" and Symfony by default loads the router (which you might not want if you do the routing already).")

*Using the Symfony container inside a legacy application isn't as straightforward as it seems: it's not usable "from the outside" as is, the kernel was not designed to be called "from the outside" and by default the router gets loaded (which you might not want if you do the routing already).*

### A real life example

In youconix's real life example,
the legacy application handled the HTTP requests,
and then called a Legacy Loader service locator to bootstrap the kernel
and be able to use some Symfony services.

![In Rachelle's real life example, the legacy application was the one handling the HTTP requests, and it then called a Legacy Loader service locator to bootstrap the kernel and be able to use some Symfony services](./031-calling-the-symfony-container-from-legacy-code/02-loader.jpg "In Rachelle's real life example, the legacy application was the one handling the HTTP requests, and it then called a Legacy Loader service locator to bootstrap the kernel and be able to use some Symfony services")

*In Rachelle's real life example, the legacy application was the one handling the HTTP requests, and it then called a Legacy Loader service locator to bootstrap the kernel and be able to use some Symfony services*

youconix made a 100% AI free talk, and I can FULLY appreciate that.

![Rachelle made a 100% AI free talk, and I can FULLY appreciate that](./031-calling-the-symfony-container-from-legacy-code/00-ai-free.jpg "Rachelle made a 100% AI free talk, and I can FULLY appreciate that")

*Rachelle made a 100% AI free talk, and I can FULLY appreciate that*
