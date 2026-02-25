# Package Manager Security in 2025: What's Next?

> **Talk Abstract**
>
> Package managers are critical infrastructure and prime targets for supply chain attacks. This talk examines recent security incidents across npm, PyPI, and other ecosystems to understand what threats apply to Composer and Packagist.
>
> We'll explore emerging security standards including SLSA, trusted publishing, build provenance attestations, and reproducible builds. You'll learn how GitHub Actions has become an attack vector, what organizations like OpenSSF and its Package Repository Working Group are doing, which improvements other language packaging ecosystems recently introduced and how two new projects funded by Germany's Sovereign Tech Agency will improve security for the PHP ecosystem.
>
> Whether you maintain packages or just run composer install, you'll gain practical insights into supply chain security threats and the tools being built to address them.

Speaker: Nils Adermann
* [Slides](https://naderman.de/slippy/slides/2025-11-28-SymfonyCon-Amsterdam-2025-Package-Manager-Security-in-2025-Whats-Next.pdf)
* [Similar video](https://www.youtube.com/watch?v=ldVFYHcUJJg)

## Recap

Nils Adermann starts by clarifying that he won't only talk about Composer or Packagist. He wants to look outward at other language ecosystems, understand what is happening to them, and bring that context back to the PHP world. He starts with a graph from Sonatype's annual supply chain report, where the number of supply chain attacks clearly goes steeply up. This isn't specific to one registry or one language: you see the same trend in every major report.

To make the threat concrete, Nils walks through a handful of recent incidents, focusing specifically on events from 2025.

### Recent attacks in the wild

The first example is **Nx S1ngularity** (August 2025), an attack on the Nx build system published to npm. The attacker gained access to a maintainer account and replaced the package with malware that ran as an npm post-install hook. The hook scanned the environment for secrets: crypto wallets, SSH keys, GitHub tokens, npm credentials, and more. What made this one novel is that it also checked whether a local LLM was installed and, if so, simply asked it to find and exfiltrate private data. Rather than hard-coding what to look for, the malware outsourced that decision to the model. The stolen data was published to public GitHub repositories where anyone could find and use it.

![npm: Nx S1ngularity (August 2025): malicious postinstall script scanning for secrets, publishing to public GitHub, and using a local LLM to extract more data](./007-package-manager-security-in-2025-whats-next/00-nx-s1ngularity.png)

The second example is the **qix incident** (September 2025). The attacker used a phishing site hosted at `npmjs.help`, a domain that looked legitimate enough to fool the target, combined with a convincing two-factor authentication reset email. The account holder reset their 2FA and the attacker gained full access. Eighteen widely-used packages were compromised, including `debug`, `chalk`, and `ansi-styles`, collectively downloaded 2.6 billion times per week. The malicious versions were live for only two hours, but that was enough: they had already been pulled into front-end builds and deployed to production systems. Browsers loaded malicious code that rewrote cryptocurrency transaction recipients and approval flows, redirecting funds to the attacker. As Nils puts it, with social engineering, attackers can bypass two-factor authentication.

![npm: The "qix" Incident (September 2025): social engineering via fake npmjs.help domain and 2FA reset email, 18 packages compromised including debug, chalk, ansi-styles](./007-package-manager-security-in-2025-whats-next/01-qix.png)

The third example attracted significant press coverage: the **Shai-Hulud worm** (September 2025), named after the creature from Dune. It is a self-replicating worm that targets CI systems. Like the others, it scans for credentials, GitHub personal access tokens, and API keys to AWS, GCP, and Azure, then uploads them to a public GitHub repository. What makes it a worm is how it propagates: it uses the npm credentials it finds to replace the package it is running from with a new version containing a post-install script that executes the worm again. It also creates new GitHub Actions workflows in any other repository the stolen tokens can access. Dependent packages that run their next update pick up the infected version, get compromised, publish their own infected versions, and the cycle continues. Within a few hours, more than 500 packages were affected, and therefore thousands of applications.

![npm: Shai-Hulud Worm (September 2025): self-replicating worm scanning for credentials, propagating via npm post-install scripts and GitHub Actions workflows, 500+ packages compromised](./007-package-manager-security-in-2025-whats-next/02-shai-hulud.png)

A second variant appeared just days before this talk: **Sha1-Hulud** (November 24-26). It entered the ecosystem through two projects with insecure GitHub Actions workflow definitions, specifically those using `pull_request_target` and `workflow_run` in ways that allow a pull request author to inject code into the workflow. This version uses a pre-install script instead of post-install, making it more likely to succeed, and if it fails to find anything useful to propagate to, it wipes the home directory of whatever system it is running on. More than 700 packages were compromised, and because the stolen credentials were published publicly, researchers were able to count credentials from at least 26,000 repositories exposed.

![npm: Sha1-Hulud Worm (November 24-26): second version using pull_request_target and workflow_run injection, pre-install scripts, 700+ packages compromised, credentials from 26k+ repositories exposed](./007-package-manager-security-in-2025-whats-next/03-sha1-hulud-second-coming.png)

The fourth example is a campaign on PyPI targeting users of Solana cryptocurrency. Attackers published packages containing malware, then published additional packages that wrapped those as dependencies but offered genuinely useful functionality. They then went to Stack Overflow and recommended those packages as solutions to real questions. The documentation was polished and the library looked helpful, so people installed it willingly. It also used social engineering to prompt users to enter their wallet seed phrases directly into the software.

The fifth and most technically inventive example is GlassWorm, a worm found on Open VSX, the Eclipse Foundation's VS Code extension marketplace. It followed a similar pattern of spreading from one extension to the next and harvesting credentials, but added some novel twists. For command and control, instead of a traditional botnet, it encoded instructions in a Solana blockchain transaction: immutable, anonymous, cheap to host, and unremarkable in network traffic. As a backup, it encoded instructions as base64 in the title and description of a Google Calendar event. Most striking of all, the obfuscated malware code used unprintable Unicode characters. If you open the file in a code editor, you see nothing, and neither does a static analyser. Even a human reviewer would have to know what they were looking for to notice that something was wrong.

### Attack vectors and an AI arms race

Stepping back from the examples, Nils identifies the main attack vectors: compromising maintainer accounts, exploiting CI pipelines (particularly GitHub Actions), dependency confusion, and typosquatting. The attack surface has also expanded beyond production servers. CI pipelines contain secrets and have the ability to publish to production systems. Developer machines carry private keys and sensitive data. With preview environments and cloud-based development tools, there are new ways in that did not exist a few years ago.

On top of that, Nils describes an AI arms race. Malware is increasingly built with AI assistance, can evolve faster, and is harder to analyse. Attackers now also typosquat AI-hallucinated package names: if an LLM suggests a package that does not actually exist, an attacker can register it in advance and wait. On the defensive side, registries and security companies are increasingly using AI to detect malware, but both sides are scaling up simultaneously.

What we want is simple: what you install and execute should not attack you. But you cannot manually review every change to every dependency, and you cannot write everything yourself.

### Security standards: SLSA and OpenSSF

The Open Source Security Foundation (OpenSSF), hosted at the Linux Foundation, has been working to define shared standards and a common language for discussing the security of software supply chains.

In SLSA (Supply-chain Levels for Software Artifacts), there's a series of levels across two main tracks. On the build track (the finalized one), the first level is about documenting how an artifact is built and collecting build logs, the next one about having those logs signed by a reliable build platform, and the highest one about isolating individual builds from each other and cryptographically guaranteeing that artifacts haven't been tampered with. The dependency track is in working draft, and is more directly relevant to package managers: from simply having a lockfile, to running something like `composer audit`, to mirroring dependencies locally, and finally to having automated policies that prevent installation of unverified or vulnerable packages.

A separate working group has published principles for package repository security, aimed at how a registry like Packagist is operated rather than how individual projects are managed. There are also multiple levels in them, across authentication, authorization, general capabilities, and CLI tooling.

### GitHub Actions as an attack surface

Nils returns to the Sha1-Hulud entry point to explain the specific GitHub Actions misconfiguration that let it in. You need to be particularly careful with two workflow trigger types: `pull_request_target` and `workflow_run`. When these are used, a pull request author can sometimes cause values from their pull request (such as the PR title) to be interpolated directly into a shell command in the workflow definition. It's a template injection vulnerability: with a carefully crafted PR title, the attacker gets the workflow to execute a shell command.

With Zizmor, a static analysis tool, you can find the places in workflow definitions where template variables are used in unsafe ways. Nils recommends it to anyone maintaining open source projects with CI.

### What other ecosystems are doing

For several years, registries have been enforcing two-factor authentication. The npm team went further than most: they removed TOTP support entirely, and now require either a hardware token or passkeys, so standard authenticator apps are no longer accepted.

With **trusted publishing**, the OIDC identity federation concept (familiar from "Sign in with Google") is applied to publishing packages. Instead of storing a long-lived API token as a CI secret, a GitHub Actions workflow requests a short-lived OIDC token from GitHub, presents it to the registry, and the registry verifies the token's authenticity with GitHub's identity provider. The registry then issues a temporary, single-use token that is only valid for uploading one specific package. There are no permanent secrets to leak or rotate, and handover between maintainers is simpler because there are no credentials to transfer. The PyPI team pioneered this, and since then, RubyGems, Crates.io, npm, and NuGet added it too.

With **reproducible builds**, when you rebuild an artifact from its source, you get a byte-for-byte identical result, so anyone can verify that the published artifact matches the published source. It's harder than it sounds: outputs differ because of timestamps embedded in zip files, the version of the zip tool used, network access during builds, and countless other environment variables. With its OSS Rebuild project, Google is attempting to do this at scale for major open source ecosystems. The NixOS community has a subproject with the same goal, and both teams are struggling with the complexity.

Nils sees **build provenance** as the practical alternative. Rather than verifying the artifact itself, you record metadata about the build: what was built, where, when, by whom, on which platform, using which workflow. For this data, there's a transparency log in Sigstore, specifically in its Rekor component. A temporary signing key is issued via OIDC, the provenance is signed, and the key is immediately discarded. You end up with a public, append-only record of all signatures that anyone can verify, with no persistent private key that could be stolen. The Kubernetes project has used this for years, the npm and PyPI teams recently added support, and Crates.io, Maven, and RubyGems are at various stages of adoption.

### The PHP ecosystem today

![Q&A: where does PHP/Composer stand compared to other package managers in terms of security?](./007-package-manager-security-in-2025-whats-next/04-how-safe.png)

Before describing what Composer is doing, Nils characterizes where PHP stands relative to these concerns.

Most PHP packages do not have a build step: the source code is what gets distributed. Packages are retrieved from a GitHub endpoint that generates a zip file of the repository at a specific commit or tag. There's a hidden security advantage: since no build process runs dependencies, a library's dependencies can't attack its build. So worms can't spread through library distribution the way they did on npm.

The downside is that these zips are not reproducible (they contain timestamps) and are not immutable (GitHub does not guarantee they will remain unchanged forever). On Packagist, only metadata is stored, and no code is hosted.

With Composer, code can also only run at specific points during installation. Post-install and pre-install scripts are only allowed in the root project, which is under the developer's control. Dependencies cannot define these hooks. However, packages designated as Composer plugins are an exception: they execute code during installation and require explicit, name-based approval from the developer. If an approved plugin is later compromised and a new malicious version is released, that version will execute on the next install. The trust placed in the plugin's distribution channel therefore needs to be proportionate.

### Composer's existing and upcoming security features

Since 2022, there's a vulnerability advisory database in Composer, along with the `composer audit` command, with which developers can check whether any installed package version has a known CVE.

In Composer 2.9, released in November of the year of this talk, security blocking was added: Composer refuses to install or update to a version of a package that appears in the vulnerability database, unless you explicitly ignore the specific advisory. That's different from `composer audit`, with which you check what is already installed. With both, you are protected both from inadvertently installing a vulnerable version and from running one that slipped through.

Next, the Composer team plans to block malware. Nils announces a new sponsorship, thanks to which Composer will get a Creative Commons-licensed malware feed, generated through a combination of LLM pre-analysis and human review, and integrated into Composer at no cost to users.

### Two projects funded by the Sovereign Tech Agency

Germany's Sovereign Tech Agency funds security improvements to critical open source infrastructure. Two Composer and Packagist projects are currently underway, organized through the PHP Foundation.

The team already partially deployed the **Transparency Log for Packages.org**. Its purpose is to make all significant events on Packagist publicly auditable: metadata changes such as a package's source URL being modified, new versions being published or removed, tag modifications in the underlying Git repository, maintainer additions and removals, ownership transfers, and even password resets on maintainer accounts. The last item matters because a password reset is a common consequence of account takeover through social engineering, and when it's recorded publicly, security researchers know there's something to investigate. The log will be accessible via both a web interface and an API, so the community can build tooling around it. With it, Packagist gets closer to level three of the OpenSSF principles for package repository security.

With the **Organizational Ownership** project, the team is solving a different problem: teams currently have no first-class way to represent their organization on Packagist. Many resort to shared user accounts with shared passwords, which makes 2FA impractical and makes access management difficult when someone joins or leaves a team. There is also no clear owner for a vendor prefix: any maintainer of any package under a given prefix can create new packages in that namespace, and there is no easy way to revoke that access across the board. The plan is to introduce organization entities that can own packages and vendor prefixes, manage membership independently of individual user accounts, and make it possible to eventually enforce 2FA across all accounts. This work is planned for 2026.

### The road ahead

Two more initiatives are on Nils's wish list.

With **OIDC authentication for Composer**, private package repositories could use the same identity federation mechanism as trusted publishing. A developer's Composer client could authenticate to a corporate repository using their company SSO, or authenticate in CI using GitHub's OIDC provider, without any stored credentials. A Shopware developer volunteered at the conference to send a pull request implementing this.

Nils considers **Artifact Integrity for Composer and Packagist** the largest and most consequential project. Today, Packagist only hosts metadata. If it started hosting artifacts, it would be exposed to all the attack vectors that affect npm and PyPI: malicious uploads, account compromises leading to tampered packages, and so on. Before that can happen safely, Packagist needs mandatory 2FA (hence the organizational ownership work), trusted publishing, and Sigstore build provenance attestations to establish that whatever artifact is stored on Packagist came from the public source code it claims to come from. With this project, maintainers of packages with real build steps (like PHPStan or PHPUnit) would also no longer need awkward workarounds to distribute their compiled artifacts, and large monorepos like Symfony would eventually no longer need sub-repository splitting.

Trusted publishing is already working as a proof of concept in Private Packagist. Scoping and planning for the broader project are ongoing. Funding conversations are in progress with Alpha-Omega, and Bunny.net has committed to providing the CDN for artifact hosting. Companies interested in contributing are encouraged to speak with Nils directly.

Nils closes by admitting that the PHP ecosystem is currently better defended than some others by accident as much as by design, but threats evolve fast enough that the community needs intentional, systematic improvements, and the team has started working on them.
