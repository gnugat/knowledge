# SymfonyCon Warsaw 2026

* [Schedule](https://live.symfony.com/2026-warsaw-con/schedule)
* [Talks, slides and speakers' socials](https://github.com/SymfonyCon/2026-talks)
* [🦣 live posts and recap thread](https://phpc.social/@loicfaugeron/117704048567012355)

![Sympony, the Symfony pony mascot, looking at the clouds, from the plane's window](./000-2026-11-symfonycon-warsaw/00-sympony-plane.jpg "Sympony, the Symfony pony mascot, looking at the clouds, from the plane's window")

*Sympony, the Symfony pony mascot, looking at the clouds, from the plane's window*

## Overview

![The Warsaw Spire tower, from the Rondo Daszyńskiego business district, right in front of where the conference took place (the Hilton Warsaw City hotel)](./000-2026-11-symfonycon-warsaw/01-warsaw-spire.jpg "The Warsaw Spire tower, from the Rondo Daszyńskiego business district, right in front of where the conference took place (the Hilton Warsaw City hotel)")

*The Warsaw Spire tower, from the Rondo Daszyńskiego business district, right in front of where the conference took place (the Hilton Warsaw City hotel)*

SymfonyCon Warsaw 2026 took place on the 26 and 27 of November,
at the Hilton Warsaw City hotel, in the Rondo Daszyńskiego business district.
Three parallel tracks plus an unconference track meant I couldn't see everything,
and I felt overwhelmed at some point.
Thankfully, with the conference taking place inside the hotel,
retreating was simple and smooth.
That's something I'd love to see again.

Three major themes emerged across the talks I attended:

**Real-time and streaming** was everywhere.
dunglas presented
[Mercure 1.0](./022-mercure-1-0-real-time-symfony-eight-years-on.md),
a fully HTTP standard alternative to WebSockets,
with its hub built into FrankenPHP.
nicolasgrekas closed the conference with
[The PHP Runtime I Want to See](./040-the-php-runtime-i-want-to-see.md),
adding background workers to FrankenPHP
so that PHP can keep connections alive without waiting for an HTTP request.
matarld showed
[the hidden cost of `return new Response()`](./012-the-hidden-cost-of-return-new-response.md),
and how Symfony 8.2 makes streaming JSON responses easy.

**Developer experience** in Symfony kept improving.
chalasr's
[Web-less Console](./002-web-less-console-standalone-apps-in-symfony-8-2.md)
walked through the Console component improvements
from Symfony 7.3 all the way to 8.2,
including a ConsoleBundle that brings the container without the HttpKernel.
imenezzine's [Beyond Mocks](./007-beyond-mocks.md)
presented the new record and replay feature for HttpClient,
inspired by PHP-VCR, which takes the pain out of mocking third party APIs.
Girgias dissected
[PHP's type system](./037-phps-type-system-dissected.md),
from zvals to what could come next.

**Security and sustainability** of the ecosystem was the third thread.
seldaek and naderman reported from the trenches of
[Composer and Packagist supply chain security](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches.md).
edorian gave a behind the scenes look at
[fixing PHP2Shell](./025-fixing-php2shell.md).
Both talks came to the same conclusion: PHP matters, it is in good hands,
but it needs funding to keep going.

fabpot opened the conference with a [keynote](./001-keynote.md)
on how AI agents changed the way he and the Symfony core team work,
from automated releases to more than one security report a day.
He shared that LLMs are really good at finding
"edge cases of an edge case of an edge case",
which can never happen in real life,
so having a human validate security reports is paramount.
He also explained he used to rely on a "grill me" skill,
which felt good at first but ended up in scope creep:
now he grills the agent instead.
The TUI component itself has been written with agents,
and I'm sad to say it shows:
it's difficult to learn as a human, especially compared to other components.

## My highlights

My top 5 talks:

1. [Beyond Mocks](./007-beyond-mocks.md) by imenezzine:
   the new hot Symfony feature, with a perfect delivery
2. [Web-less Console](./002-web-less-console-standalone-apps-in-symfony-8-2.md)
   by chalasr: standalone CLI apps with the same DX as controllers
3. [The PHP Runtime I Want to See](./040-the-php-runtime-i-want-to-see.md)
   by nicolasgrekas: background workers in FrankenPHP
4. [PHP’s Type System Dissected](./037-phps-type-system-dissected.md)
   by Girgias: I can only greatly recommend ANY of her talks
5. [Mercure 1.0](./022-mercure-1-0-real-time-symfony-eight-years-on.md)
   by dunglas: now I want to try this at home!

There were some talks on important topics too, here's my top 3:

1. [Ten Easy Steps Towards a More Inclusive Workplace](./021-ten-easy-steps-towards-a-more-inclusive-workplace.md)
   by Skoop
2. [Composer & Packagist Supply Chain Security](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches.md)
   by seldaek and naderman
3. [Fixing PHP2Shell](./025-fixing-php2shell.md) by edorian

And some honourable mentions:

* [The Hidden Cost of `return new Response()`](./012-the-hidden-cost-of-return-new-response.md)
  by matarld
* [Your Parents Holidayed in Yugoslavia](./008-your-parents-holidayed-in-yugoslavia.md)
  by marek
* [Calling the Symfony Container from Legacy Code](./031-calling-the-symfony-container-from-legacy-code.md)
  by youconix

## Overall impression

Overall a good experience:
it was great to reconnect with some people, watch some interesting talks,
visit the city a bit (the Palace of Culture and Science lit in green is iconic),
and grab some swag, including API Platform's collector stickers
and a second Sympony plush (for better pair programming).

![The Pałac Kultury i Nauki (Palace of Culture and Science), lit in green. An iconic landmark from Warsaw](./000-2026-11-symfonycon-warsaw/02-palace-of-culture.jpg "The Pałac Kultury i Nauki (Palace of Culture and Science), lit in green. An iconic landmark from Warsaw")

*The Pałac Kultury i Nauki (Palace of Culture and Science), lit in green. An iconic landmark from Warsaw*

![I was able to grab some swag, including some collector stickers: API Platform came up with One Piece, Dragon Ball, Naruto and Sailor Moon themed stickers. There are also some Symfony logo stickers, a Doctrine logo sticker, two composer / packagist stickers and two I <3 PHP stickers (should have been I <? PHP, but hey, you get what you get).](./000-2026-11-symfonycon-warsaw/03-swag-stickers.jpg "I was able to grab some swag, including some collector stickers: API Platform came up with One Piece, Dragon Ball, Naruto and Sailor Moon themed stickers. There are also some Symfony logo stickers, a Doctrine logo sticker, two composer / packagist stickers and two I <3 PHP stickers (should have been I <? PHP, but hey, you get what you get).")

*I was able to grab some swag, including some collector stickers: API Platform came up with One Piece, Dragon Ball, Naruto and Sailor Moon themed stickers. There are also some Symfony logo stickers, a Doctrine logo sticker, two composer / packagist stickers and two I \<3 PHP stickers (should have been I \<? PHP, but hey, you get what you get).*

![I also got a second Sympony plush, the Symfony pony mascot. DOUBLE THE TROUBLE!!! err I mean, for better pair programming.](./000-2026-11-symfonycon-warsaw/04-sympony-plush.jpg "I also got a second Sympony plush, the Symfony pony mascot. DOUBLE THE TROUBLE!!! err I mean, for better pair programming.")

*I also got a second Sympony plush, the Symfony pony mascot. DOUBLE THE TROUBLE!!! err I mean, for better pair programming.*

The next SymfonyCon is scheduled to take place in Rotterdam,
on the 2 and 3 of December 2027.
