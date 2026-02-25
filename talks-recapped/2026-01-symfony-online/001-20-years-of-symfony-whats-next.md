# 20 Years of Symfony, What's Next?

Speaker: Fabien Potencier
* [Video](https://www.youtube.com/watch?v=_UU_ZIwgBv0)

## Recap

In his keynote at SymfonyCon Amsterdam 2025, Fabien Potencier celebrates twenty years of Symfony, releases Symfony 8 live on stage, and shares where he wants to take the project next. Symfony has been a public project for twenty years, and Fabien started writing it twenty-one years ago, in July 2004. He made the first commit in Subversion in October 2005. In the two decades since, the framework was rebuilt once (Symfony 2.0, 2011), the team added a flexible installer (Flex, 2017) and launched a learning platform (SymfonyCasts, 2019), and the project grew so much that it's hard to fully measure.

### Symfony in numbers

There's a live download counter at symfony.com/stats, at around 25 million downloads per day. Fabien admits the raw figure is noisy, as it includes CI pipelines, test runs, and demo environments. He finds the proportions more revealing.

From the monorepo and its poly-repo splits, the team publishes 282 packages. That is 0.06% of all packages on Packagist. There are roughly 3 billion installs per month on Packagist. When Fabien ran the maths, he found that **Symfony packages account for approximately 25% of all PHP package installs worldwide**, and he rechecked the arithmetic ten times. Most of these installs are for Symfony's components rather than the full-stack framework, as the components are embedded inside Laravel, API Platform, Composer itself, and virtually every major PHP project.

With each major version, new components get added: there were 21 in Symfony 2, and five or six more came with each release since. In Symfony 8, the new ones are **Emoji, JsonPath, JsonStreamer, ObjectMapper, and TypeInfo**.

Beyond components, the team maintains 111 integration bridges spanning notifier, mailer, messenger, translation, and lock. For each release, around 180 tags are now created across the monorepo and its subtree splits.

### Live on stage: releasing Symfony 8

Six years ago in Amsterdam, Fabien released Symfony 5 live on stage. He decided to do the same for Symfony 8.

It almost went badly. An hour before the keynote, he restarted the git subtree splitter (hosted on upsun) and picked a command from his shell history, one that included a `--scratch` flag, meaning "delete everything and start over." With that flag, fifteen years of commits had to be reprocessed, a job that takes about a day. **In more than thirty years of software development, this was the first time Fabien had successfully restored from a backup.** He credits upsun for keeping one.

Fabien then did the release live on stage: preparing the 8.0 branch, generating the changelog from structured commit messages, crediting sponsors (PhpStorm, Sulu, redirection.io, Private Packagist, SensioLabs), tagging the monorepo, syncing tags to all 180 subtree-split repositories, creating GitHub releases, and publishing the blog post. By the end of the talk, running `symfony new myapp` already gave you a Symfony 8 skeleton.

### Let's talk about AI

![Let's talk about AI title slide](./001-20-years-of-symfony-whats-next/02-lets-talk-about-ai.png)

Fabien uses LLMs daily, primarily Claude Code and Cursor. He admits he discards most of the generated code, and uses it as a starting point, especially for JavaScript where he is outside his comfort zone. But the question he has been asking himself is whether the repetitive, low-value tasks he feeds to an LLM interactively could be packaged into automated agents.

His requirements for such an agent: controllable output, near-100% accuracy, cheap (favoring smaller or local models over frontier ones), and no vendor lock-in. He is deliberately avoiding features specific to Cursor or Claude Code so that the same approach could run on any model.

#### Can AI improve the Symfony developer experience?

Fabien sees **upgrading code** as the clearest opportunity. With every minor Symfony release, things get deprecated. Existing tools like Rector help, but they don't cover everything, and writing rules takes significant effort. With an LLM and a well-scoped context, you can handle cases that are too varied or too contextual for static analysis.

To do this, Fabien builds a **deterministic context**. Rather than letting the LLM search the codebase freely (which costs tokens and time), he uses what the framework already knows: which commands exist, which services are registered, and which routes are declared. With a purpose-built tool, you can give the LLM exactly the files relevant to a specific deprecation, nothing more.

Fabien keeps the guide format minimal on purpose: a short Markdown file, one per deprecation, containing a one-sentence description and a before/after code snippet.

![Deprecation guide: before, setHelp called in configure()](./001-20-years-of-symfony-whats-next/03-before.png)

![Deprecation guide: after, help moved to AsCommand attribute](./001-20-years-of-symfony-whats-next/04-after.png)

The example Fabien walks through is the `setHelp()` deprecation: commands using the `#[AsCommand]` attribute should now declare their help text as a property of that attribute rather than calling `$this->setHelp()` in `configure()`. The guide also gives the constraints: if the help string references a dynamic variable, the migration is not safe and should be skipped, and if `configure()` becomes empty after the change, it should be removed entirely. With a focused task and a focused context, Fabien gets a reliable result.

Fabien also sees potential in the **Maker Bundle**, with which you can already scaffold controllers, commands, and entities. The current limitation is composability: when you need to support multiple ORMs or multiple template engines, static templates become unmanageable. With an LLM, the result can instead be composed from snippets ("here is how to add a Doctrine getter; here is what changes if you are on PHP 8.x with attributes"), and assembled correctly for the project's actual configuration. Fabien thinks this would help most when updating existing files, which the Maker Bundle doesn't handle well today.

![Maker Bundle: LLM-powered composability for generated and updated files](./001-20-years-of-symfony-whats-next/05-maker.png)

The same goes for **`recipes:update`**: the command updates Flex recipe files, but leaves conflicts for you to resolve manually. With an LLM that knows the project's current configuration, those conflicts could be resolved, and Fabien wants to go further, with composable recipes: a third-party bundle would then contribute to a shared config file like the security configuration, rather than shipping a standalone fragment.

For **debugging**, Fabien wants to rely on what Symfony already instruments: the profiler already captures logs, exception messages, container metadata, and route tables for every request, all as structured data. Give a profiler token to an LLM alongside the relevant source files, and it has the precise context it needs to diagnose a problem without any free-form search.

#### The principles behind making it work

When you split work into narrow, well-defined tasks, you get more accurate results and fewer hallucinations. If a human can't make sense of a task description, the context is probably too noisy. According to Fabien, **LLMs and humans need the same things**: clear descriptions, concrete examples, minimal irrelevant detail.

It also helps that, in a Symfony project, the generated code (PHP, YAML, JSON) can be validated syntactically and semantically. You can also run the test suite to check it. If you feed errors back to the LLM in a correction loop, with an LLM-as-judge step at the end to check stylistic alignment with the project, you can get smaller models close to the accuracy of frontier models.

#### Using Symfony to build AI applications

![Invokable Commands and Input Attributes](./001-20-years-of-symfony-whats-next/00-invokable-commands.png)

Fabien makes the case that Symfony is already well-equipped for building AI-powered applications. Most LLM interactions are HTTP calls with streaming responses, which you can already do with the HttpClient component. You can use Twig to compose dynamic prompts that incorporate RAG context or user-provided variables. Multi-step agent pipelines map onto the Workflow component, you can run local models with the Process component, and handle structured LLM outputs with the Serializer.

And there is **Symfony AI**, an incubating project in which Chris Liddell and Oscar Codesal bring dedicated LLM abstractions directly into the Symfony ecosystem. Fabien describes the volume of work they have put in as "literally crazy." A dedicated keynote by Chris was scheduled for the following morning.

#### Optimizing Symfony itself for the AI world

The last question Fabien raises is whether the team should do anything differently now that people use LLMs to read the documentation and generate Symfony code.

He thinks it's mostly about consistency. You can already get machine-readable data out of Symfony (the container, the routes, the CLI command list), and that data is gold for an LLM context. What Fabien wants to improve is **documentation quality**.

The current CHANGELOG is inconsistent: deprecations sometimes include before/after examples, sometimes do not. Fabien proposes making this systematic: one Markdown file per deprecation, with a clear description and code examples, which can then be aggregated into the CHANGELOG and linked from it.

![Better exceptions: terminal exceptions render as plain text with readable stack traces](./001-20-years-of-symfony-whats-next/01-better-exceptions.png)

The same principle applies to pull request descriptions. Fabien ran an experiment eight months ago: he gave Claude a well-written Symfony PR description, one with clear rationale and before/after samples, and asked it to upgrade a project accordingly. The result was good. So for Fabien, when you make documentation more useful to humans, you also make it more useful to LLMs, and the effort pays off even if the AI use cases never materialise.

Fabien invited anyone interested to work with him on these prototypes at the hackathon on Saturday: the upgrade agent, the LLM-powered Maker, and the composable recipe resolver.
