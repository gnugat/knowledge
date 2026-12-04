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

The Composer and Packagist maintainers have gone to great lengths to protect us.
In Composer, there's a "policy" config, and its defaults are here to protect you.

![In Composer, there's a "policy" config, the defaults are here to protect you.](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches/00-policy.jpg "Composer comes with a \"policy\" config, the defaults are here to protect you.")

*In Composer, there's a "policy" config, the defaults are here to protect you.*

Fun fact: Composer was born at Symfony events.
seldaek and naderman met at SymfonyLive Paris in 2010,
started Composer in 2011, and announced Private Packagist
at SymfonyCon Berlin in 2016.

### Packagist in numbers

* monthly installs are now about 2.5 times what they were a year ago,
  on a "to the moon" exponential curve
  (probably agents installing things in the background:
  more pull requests, more issues, more CI runs)
* 17 billion requests over the last 30 days,
  around 600 million a day on weekdays
* peaks at 37,000 requests per second (bursts),
  10,000 to 12,000 at a typical daily peak
* the vast majority goes through the CDN, and about 5% reaches the Symfony app
* 76 TB of transfer a month, mostly JSON metadata
  (the zip archives are still served by GitHub)

### Last year's plan

At SymfonyCon Amsterdam 2025, they outlined a plan,
and most of it has shipped since:

* blocking packages with security advisories (Composer 2.9)
* malware blocking (Composer 2.10)
* a transparency log, funded by the Sovereign Tech Agency
* organizational package ownership, funded and started in 2026
* enforcing 2FA on Packagist.org
* artifact integrity, which was looking for a funder (and found one)

### A year of attacks

2026 was busy:

* fake Laravel utilities showing up early in the year,
* researchers looking into the security of Packagist itself,
* security releases of Composer and Packagist in April, May, October and November,
* the Intercom and Laravel Lang attacks,
* npm worms making their way into PHP packages over the summer,
* PHP2Shell, and vulnerabilities in Git and Nginx on their own infrastructure.

Until June 2026, a release worked like this:
push a git tag, it gets picked up on Packagist.org,
where the commit hash and a URL to the zip file get stored,
then `composer install` downloads from that URL.

Every install can be traced back to a commit,
but tags can be deleted and recreated to point at another commit,
and on Packagist, the version followed along.

And since the zip is built on the fly by GitHub, it can't be checksummed or signed.

The commit is pinned in the lock file, so running `composer install` was safe,
but with `composer update`, you'd get the moved tag.

* **Intercom** (late April):
  attackers took over a GitHub account with access to several repositories,
  and moved existing tags to new commits containing malware.
  They also changed the package `type` to `composer-plugin`,
  because plugins run during `composer update`,
  before you get a chance to review what landed in `vendor`.
  With `allow-plugins`, you're asked for permission first,
  but "it's Intercom, sure, I guess they have a reason" is an easy trap.
  Socket and Aikido flagged it, and it was taken down within minutes.
* **Laravel Lang**: stolen tokens again,
  hundreds of tags moved, and malware in `autoload.files`,
  so it runs as soon as the Composer autoloader is loaded,
  without even calling the package's code.
* **npm worms**: infected JavaScript build files (or even font files)
  committed into PHP packages that ship front-end assets.
  It isn't enough to only scan `composer.json` dependencies.

Today's malware steals credentials:
cloud access, SSH keys, `.env` files, crypto wallets, anything sensitive.

In all these attacks, the targets are developers, CI systems and agents with push access to GitHub.

Even if you match what's on GitHub, you're not protected
if the developer's machine can push to it.

Existing versions get rewritten,
plugins and autoload files are used to skip user interaction,
and it's happening in every ecosystem, not just PHP.

### Detection

* malware feeds: Aikido (who seem to always be awake on Saturday at 2am
  to flag things published Friday at midnight), and Socket, also a sponsor
* new admin tools on Packagist, to flag packages, track removal reasons,
  and freeze packages when an account takeover is suspected
* a public transparency log of every package activity:
  maintainers added or removed, ownership transfers, deletions, freezes,
  the commit of every version, and even maintainers' password resets
  ("all the maintainers of this package I rely on reset their password
  yesterday, maybe I should be careful").
  It'll get an API so security firms can turn it into risk signals,
  and a tamper-evident design so third parties notice if it's modified

### Prevention: dependency policies

In Composer 2.10, dependency policies were introduced,
to decide whether packages can be installed or updated to,
for security advisories, malware, abandoned packages,
and your own custom allow and deny lists:

* **malware**: blocked on update AND install, by default.
  You can disable it "if you're feeling a little YOLO", but don't:
  so few packages get flagged that there's no reason to
* **advisories**: blocked on update only.
  If installs were blocked, every CI and deployment would break
  as soon as an advisory gets published,
  so you get a warning and decide whether it applies to you
* **abandoned**: informational by default, can be made blocking

The blocks can be bypassed temporarily,
but if you do, use a partial update on the one package you need,
not a free for all update of everything.

### Prevention: immutable versions

Since June, stable versions on Packagist.org are immutable:
when a tag is moved, the version keeps pointing to the original commit,
and gets a "this was re-tagged" warning
(move the tag back and the warning goes away).

Once a tag is published, it spreads to all sorts of systems,
and when tags get rewritten, attackers can take over silently.

Dev versions are tied to branches, so they still move.

Deleting a version is now a soft delete:
it's no longer installable, but its trail remains.

So if you published a broken release, don't delete and re-tag it:
it won't work, and they can't fix it for you.

Just tag the next version.

With up to 10 million per component and four components,
you won't run out of version numbers.

### Prevention: cooldown

In the latest Composer, there's a cooldown policy
(`minimum-release-age` in the abstract):
new versions are held back for the period you define.
Malware scanning isn't hooked into publishing:
new versions get scanned after they're published,
and sometimes need a human review, which can take hours.
seldaek and naderman recommend a few hours to one day.

But with a cooldown, security releases get delayed too,
and those can't be exempted
(whoever can publish a version may also be able to publish an advisory).
If you need one urgently, bypass the policy for that single package.

### Accounts and organizations

Account takeovers are at the heart of these attacks, so:

* security keys (hardware keys, passkeys) for Packagist accounts,
  rolling out in the coming weeks
* the 2FA status of maintainers will become public,
  and logged in the transparency log
* an "advanced account protection" mode requiring a hardware key
  for any sensitive action, likely mandatory for high risk accounts:
  no more maintaining something the size of Symfony without one
* organizations on Packagist.org (funded by the Sovereign Tech Agency),
  in private testing since the summer:
  team management with permissions, mandatory 2FA for owners,
  an activity log, and policies (e.g. only corporate email addresses)
* later: explicit, public ownership of vendor prefixes,
  and package ownership moving to organizations

Scary story: while reaching out to companies maintaining commercial SDKs,
they found many packages from large, well known enterprises
(Meta, among others) maintained by a couple of ex-employees
using their private email addresses,
with nobody still at the company having any access.

### Git, re-implemented in PHP

Like Symfony, they've had their share of security reports and hardening,
plus emergencies like patching Brotli
(they compiled it themselves after waiting days for Ubuntu).

They dropped support for Subversion, Perforce and Mercurial
(everything is on Git anyway), to remove that attack surface.

And then they replaced Git itself with a PHP client
("thanks to Claude being amazing, it was pretty easy").

Not a full spec re-implementation, just what Composer needs
(reading the bits of metadata needed to sync versions),
to reduce the risk surface: CVEs in git were published
a couple of days after they merged it, a happy accident.

I think [this Packagist PR](https://github.com/composer/packagist/pull/1925)
is the one they were talking about.

### Main takeaways

For Symfony apps:

* keep Composer up to date on ALL machines
  (laptop, Docker images, CI, server, every stray `composer.phar`),
  or you miss out on the latest protections
* set the cooldown policy to 1 day:
  it's the one policy that isn't enabled by default
* don't disable the policies that are enabled by default
* commit the lock file (15 years on, it still needs saying),
  and review its diff
* be very suspicious of `allow-plugins`: the less you trust, the better
  (the slide showed `symfony/flex`, `symfony/runtime` and `php-http/discovery`
  as trustworthy).
  A random package suddenly asking to be a plugin is a big red flag
* avoid dev versions: they're moving targets that scanners can't easily flag.
  If you must, allow dev stability for that one package only,
  not `minimum-stability: dev` for everything

![You have a Symfony app? Set cooldown policy to 1 day, update your composer on ALL machines (laptop, CI, server, etc). Be very suspicious of allow-plugins, the less you trust the better (the slide shows symfony/flex, symfony/runtime and php-http/discovery as trustworthy)](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches/02-symfony-app.jpg "You have a Symfony app? Set cooldown policy to 1 day, update your composer on ALL machines (laptop, CI, server, etc). Be very suspicious of allow-plugins, the less you trust the better (the slide shows symfony/flex, symfony/runtime and php-http/discovery as trustworthy)")

*You have a Symfony app? Set cooldown policy to 1 day, update your composer on ALL machines (laptop, CI, server, etc). Be very suspicious of allow-plugins, the less you trust the better (the slide shows symfony/flex, symfony/runtime and php-http/discovery as trustworthy)*

For package maintainers:

* enable 2FA on Packagist and GitHub, and get a hardware key (like a YubiKey)
  and learn to use it before it becomes mandatory
* don't re-tag, don't use shared accounts,
  and move to organizations once they're available
* GitHub push access is enough to publish a package:
  know which tokens and access you have lying around
* GitHub Actions are dependencies too, and a vector of attack
  (most of the npm malware spread through them):
  pin every action to its full commit SHA,
  and use [zizmor](https://docs.zizmor.sh/) to lint your GitHub Actions YAML.
  With [zizmorify](https://github.com/Seldaek/zizmorify), a Claude skill by seldaek,
  you can add zizmor and its action to your project and fix the findings
  (GitHub is also introducing lock files for actions)
* watch your packages and the transparency log,
  and be reachable at the email address configured on Packagist
  (for example, to read the "re-tag blocked" emails)

![GitHub Actions are also dependencies as well as a vector of attack. Make sure to pin any action with the full commit SHA. Use zizmor to lint your GitHub Actions YAML](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches/01-github-actions.jpg "GitHub Actions are also dependencies as well as a vector of attack. Make sure to pin any action with the full commit SHA. Use zizmor to lint your GitHub Actions YAML")

*GitHub Actions are also dependencies as well as a vector of attack. Make sure to pin any action with the full commit SHA. Use zizmor to lint your GitHub Actions YAML*

And if you get compromised:
revoke all GitHub tokens and sessions, rotate your CI secrets,
contact Packagist to freeze the package while you clean up,
check the transparency log for anything unexpected,
release a fixed version, and tell your users which versions to avoid
(the Packagist team can help flag them in the UI and in Composer).

### Coming to Composer

Artifact integrity, funded by Alpha-Omega
(something they'd wanted for many years):
package archives hosted by Packagist instead of GitHub,
then signatures, build provenance, short lived and scoped tokens,
trusted publishing from CI without tokens,
and eventually a `composer publish` command.

With this, you get immutable, verifiable artifacts (checksums, signatures),
monorepos publishing packages without requiring a subtree split per package
(imagine only downloading the parts of the AWS SDK you use),
build steps for PHARs like PHPStan,
and mirrors that can't modify archives on the fly.

But only the transport gets protected:
if there's malware on GitHub, you'll safely get the malware.

You still need to review your dependencies.

![Coming to composer: immutable artifacts, monorepos that can publish packages without requiring a subtree split per package and even build steps for PHARs like PHPStan](./020-composer-and-packagist-supply-chain-security-report-from-the-trenches/03-coming.jpg "Coming to composer: immutable artifacts, monorepos that can publish packages without requiring a subtree split per package and even build steps for PHARs like PHPStan")

*Coming to composer: immutable artifacts, monorepos that can publish packages without requiring a subtree split per package and even build steps for PHARs like PHPStan*

Still looking for funding: client side verification,
a hardened build environment for packages that don't build in CI,
more infrastructure hardening,
and maybe a Composer Vet, inspired by Rust's cargo vet.

### Funding

PHP is underfunded, and Composer needs funds!

In 2026, it costs about $1 million to operate and maintain Composer and Packagist,
when they'd need about $1.4 million to do what they planned.

About half is covered by Private Packagist,
the rest by sponsors (infrastructure credits and money).

They're not after individual donations (that's what the PHP Foundation is for):
if you're a large enterprise depending on PHP, get in touch.

Maybe we should start an OnlyPhar.

Imagine vibe coding a Rust clone of Composer, just because "speed",
and completely missing out on all the security hardening
that's been happening and is still happening.

So grateful for seldaek's, naderman's and everyone's work to keep us safe.

It felt unreal to see them both on stage,
and they delivered the talk with lots of contagious energy.
