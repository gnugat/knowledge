# Composer & Packagist Supply Chain Security: Report from the trenches

> **Talk Abstract**
>
> At SymfonyCon 2025 we asked “Package Manager Security in 2025: What’s Next?” and
> outlined our long term supply chain security strategy.
> Reality caught up with us fast!
>
> The PHP ecosystem has been hit by the same class of supply chain attacks that
> has repeatedly hit npm and PyPI: taken-over GitHub accounts and stolen access
> tokens used to publish malicious tags on packages the attackers had no
> legitimate access to.
> This talk walks through what we changed across Composer and Packagist in
> response, and what is still in flight.
>
> Our response came in two phases.
> First, detection: the Aikido malware feed integrated into Packagist.org, a
> public transparency log that helped analyze attacks.
> Then the prevention work: Composer 2.10's unified dependency policy framework
> covering malware, advisories, and abandoned packages, stable version
> immutability on Packagist.org so tagged releases can no longer be silently
> rewritten.
> We’ll look at more recent changes like Composer 2.11’s minimum-release-age
> configuration, maintainer security posture and MFA status publication on
> Packagist, and the new organization level ownership and controls over
> open-source packages on Packagist.org.
>
> We’ll provide concrete tips and best practices for keeping your own supply chain
> secure, and give an outlook into what we have planned for 2027.

Speakers: Jordi Boggiano (seldaek) and Nils Adermann (naderman)
* [Slides](https://naderman.de/slippy/slides/2026-11-26-SymfonyCon-2026-Warsaw-Composer-and-Packagist-Supply-Chain-Security-Report-from-the-trenches.pdf)
* [🐙 github (seldaek)](https://github.com/Seldaek)
* [🦣 mastodon (seldaek)](https://mastodon.social/@seldaek)
* [🐙 github (naderman)](https://github.com/naderman)
* [🦣 mastodon (naderman)](https://phpc.social/@naderman)

## Recap

Composer and Packagist have gone to great lengths to protect us.
Composer comes with a "policy" config, and its defaults are here to protect you.

![Composer comes with a "policy" config, the defaults are here to protect you.](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches/00-policy.jpg "Composer comes with a \"policy\" config, the defaults are here to protect you.")

*Composer comes with a "policy" config, the defaults are here to protect you.*

### Main takeaways

* keep Composer up to date on ALL machines (laptop, CI, server, etc)
* set the cooldown policy to 1 day
* be very suspicious of `allow-plugins`: the less you trust, the better
  (the slide showed `symfony/flex`, `symfony/runtime` and `php-http/discovery`
  as trustworthy)
* GitHub Actions are dependencies too, and a vector of attack:
  pin every action to its full commit SHA,
  and use [zizmor](https://docs.zizmor.sh/) to lint your GitHub Actions YAML
  (GitHub is also introducing lock files for actions)

![You have a Symfony app? Set cooldown policy to 1 day, update your composer on ALL machines (laptop, CI, server, etc). Be very suspicious of allow-plugins, the less you trust the better (the slide shows symfony/flex, symfony/runtime and php-http/discovery as trustworthy)](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches/02-symfony-app.jpg "You have a Symfony app? Set cooldown policy to 1 day, update your composer on ALL machines (laptop, CI, server, etc). Be very suspicious of allow-plugins, the less you trust the better (the slide shows symfony/flex, symfony/runtime and php-http/discovery as trustworthy)")

*You have a Symfony app? Set cooldown policy to 1 day, update your composer on ALL machines (laptop, CI, server, etc). Be very suspicious of allow-plugins, the less you trust the better (the slide shows symfony/flex, symfony/runtime and php-http/discovery as trustworthy)*

![GitHub Actions are also dependencies as well as a vector of attack. Make sure to pin any action with the full commit SHA. Use zizmor to lint your GitHub Actions YAML](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches/01-github-actions.jpg "GitHub Actions are also dependencies as well as a vector of attack. Make sure to pin any action with the full commit SHA. Use zizmor to lint your GitHub Actions YAML")

*GitHub Actions are also dependencies as well as a vector of attack. Make sure to pin any action with the full commit SHA. Use zizmor to lint your GitHub Actions YAML*

### Composer re-implemented git in PHP

Not a full spec re-implementation, just what Composer needs,
to reduce the risk surface (CVEs in git were published
a couple of days after they merged it).
I think [this Packagist PR](https://github.com/composer/packagist/pull/1925)
is the one they were talking about.

### Coming to Composer

Immutable artifacts,
monorepos publishing packages without requiring a subtree split per package,
and even build steps for PHARs like PHPStan.

![Coming to composer: immutable artifacts, monorepos that can publish packages without requiring a subtree split per package and even build steps for PHARs like PHPStan](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches/03-coming.jpg "Coming to composer: immutable artifacts, monorepos that can publish packages without requiring a subtree split per package and even build steps for PHARs like PHPStan")

*Coming to composer: immutable artifacts, monorepos that can publish packages without requiring a subtree split per package and even build steps for PHARs like PHPStan*

### Funding

PHP is underfunded, and Composer needs funds!
Maybe we should start an OnlyPhar.

Imagine vibe coding a Rust clone of Composer, just because "speed",
and completely missing out on all the security hardening
that's been happening and is still happening.
So grateful for seldaek's, naderman's and everyone's work to keep us safe.

It felt unreal to see them both on stage,
and they delivered the talk with lots of contagious energy.
