# Beyond Mocks

> **Talk Abstract**
>
> Symfony applications rarely live alone.
> They communicate with payment providers, identity services, messaging platforms,
> AI APIs, and countless external systems.
> But as these integrations grow, testing them becomes increasingly difficult: too
> many mocks, fragile fixtures, outdated assumptions, and tests that no longer
> reflect reality.
>
> In this talk, we will explore modern approaches to testing HTTP integrations in
> Symfony applications.
> We will go beyond traditional mocking strategies and discover how to build tests
> that are both reliable and maintainable.
>
> Using Symfony HttpClient as a foundation, we will look at practical techniques
> to improve the developer experience: from controlling HTTP responses, to
> recording and replaying real interactions, to validating that our application
> still respects external API contracts.
>
> You will learn how to design a testing strategy that gives confidence without
> sacrificing speed, making your integrations easier to evolve and safer to
> maintain.

Speaker: Imen Ezzine (imenezzine)
* [Slides](https://imenezzine.github.io/symfony-con-warsaw-2026/)
* [🐙 github](https://github.com/imenezzine)
* [New in Symfony 8.2: HTTP Recorder](https://symfony.com/blog/new-in-symfony-8-2-http-recorder)
* [Pull request #63781](https://github.com/symfony/symfony/pull/63781)

## Recap

It's the new hot Symfony feature, inspired by PHP-VCR.
I've been following the PR from a distance
(opened by imenezzine in March 2026, merged in October)
and was excited to learn it finally got merged in Symfony 8.2!

The code samples below come from the
[New in Symfony 8.2: HTTP Recorder](https://symfony.com/blog/new-in-symfony-8-2-http-recorder)
article and the description of the
[pull request](https://github.com/symfony/symfony/pull/63781).

### The problem

Have you ever written a mock for a third party API endpoint by hand?
Not only is it tedious (one of the slides showed a mock file over 9000 lines long),
it can also become outdated without you realising.
The alternative is to make slow, live calls in your tests.

![The problem: Have you ever written manually a mock for a third party API endpoint? Not only is it tedious, but it can become outdated without you realising.](./007-beyond-mocks/00-problem.jpg "The problem: Have you ever written manually a mock for a third party API endpoint? Not only is it tedious, but it can become outdated without you realising.")

*The problem: Have you ever written manually a mock for a third party API endpoint? Not only is it tedious, but it can become outdated without you realising.*

### The solution: RecorderHttpClient

`RecorderHttpClient` decorates the HttpClient transport
(so it covers the default client and all the scoped ones)
and records requests and responses as HAR files.
HAR is an existing standard (it wasn't invented for this feature):
human-readable, easy to review in pull requests,
and supported by browser dev tools.

It's driven by the `SymfonyExtension` of the PHPUnit Bridge
(registered in `phpunit.dist.xml` by the Flex recipe),
so all that's needed is to enable it in the `test` environment:

```yaml
# config/packages/http_client.yaml
when@test:
    http_client:
        recorder: true
```

Then add the `#[UseRecord]` attribute to the tests that call external APIs:

```php
use Symfony\Bridge\PhpUnit\Attribute\UseRecord;
use Symfony\Bundle\FrameworkBundle\Test\KernelTestCase;

class ExchangeRatesTest extends KernelTestCase
{
    #[UseRecord]
    public function testGetRate(): void
    {
        $exchangeRates = static::getContainer()->get(ExchangeRates::class);

        $this->assertSame(1.08, $exchangeRates->getRate('EUR', 'USD'));
    }
}
```

And run it once with the `SYMFONY_HTTP_RECORDER` environment variable,
to make the real requests and record them:

```console
$ SYMFONY_HTTP_RECORDER=missing vendor/bin/phpunit --filter testGetRate
```

This creates `tests/Service/ExchangeRatesTest/testGetRate.har`, next to the test.
Commit it: from now on, every run (CI included) replays it.

The attribute can also name the file, be shared across tests,
or be set on the whole class:

```php
// custom file name, relative to the test file directory
#[UseRecord('my_record.har')]
public function testRandom(): void {}

// with a data provider, one file per data set: testRandom@dataSetName.har
#[UseRecord]
#[DataProvider('provideRandom')]
public function testRandom(string $seed): void {}

// on the class: applies to every test method
#[UseRecord]
class GetRandomControllerTest extends WebTestCase {}
```

![The solution: RecordHttpClient, an implementation of HttpClient that can record Request / Response (stores it as a HAR file). Then on top of your test method, you add the attribute UseRecord, which sets which HAR file to use. Finally, the SYMFONY_HTTP_RECORDER env var sets which mode to use when running the tests](./007-beyond-mocks/01-solution.jpg "The solution: RecordHttpClient, an implementation of HttpClient that can record Request / Response (stores it as a HAR file). Then on top of your test method, you add the attribute UseRecord, which sets which HAR file to use. Finally, the SYMFONY_HTTP_RECORDER env var sets which mode to use when running the tests")

*The solution: RecordHttpClient, an implementation of HttpClient that can record Request / Response (stores it as a HAR file). Then on top of your test method, you add the attribute UseRecord, which sets which HAR file to use. Finally, the SYMFONY\_HTTP\_RECORDER env var sets which mode to use when running the tests*

### Four modes

The attribute only selects the file.
Whether a test can reach the network is decided when running the tests,
so you can't commit a test that makes real requests by mistake:

* `replay` (the default): replays the HAR file,
  and throws a `HarEntryNotFoundException` when a request isn't in it,
  without ever reaching the network
* `missing`: replays the HAR file,
  and makes and records only the requests that aren't in it
  (for the first recording, or adding a new call)
* `record`: always makes the real requests
  and rewrites the HAR files of the tests that run
  (to refresh them after an API change)
* `passthrough`: makes the real requests without reading or writing HAR files
  (to check the tests against the live services)

```console
# refresh every recorded test of a class
$ SYMFONY_HTTP_RECORDER=record vendor/bin/phpunit tests/Controller/GetRandomControllerTest.php

# record what is missing in a group, keep what is already there
$ SYMFONY_HTTP_RECORDER=missing vendor/bin/phpunit --group payment
```

Tests without `#[UseRecord]` aren't affected: their requests are sent as usual.

![There are four modes: passthrough, don't use any mocks, make the real request to the external service. record, same as passthrough, but this time record the request / response in HAR files, existing HAR files are rewritten. missing, same as record, but only records if there are no existing HAR files. And the default mode is replay: use the HAR files instead of making real requests, if the HAR file doesn't exist, it'll fail](./007-beyond-mocks/02-modes.jpg "There are four modes: passthrough, don't use any mocks, make the real request to the external service. record, same as passthrough, but this time record the request / response in HAR files, existing HAR files are rewritten. missing, same as record, but only records if there are no existing HAR files. And the default mode is replay: use the HAR files instead of making real requests, if the HAR file doesn't exist, it'll fail")

*There are four modes: passthrough, don't use any mocks, make the real request to the external service. record, same as passthrough, but this time record the request / response in HAR files, existing HAR files are rewritten. missing, same as record, but only records if there are no existing HAR files. And the default mode is replay: use the HAR files instead of making real requests, if the HAR file doesn't exist, it'll fail*

### Keeping secrets out of recordings

HAR files get committed, so they must not contain credentials.
By default, secrets in requests and responses are replaced with `[REDACTED]`
before anything is written to disk:
headers like `Authorization`, `Cookie` and `X-Api-Key`,
and query string, form and JSON fields like `password`, `api_key`,
`client_secret` and `access_token`.
For example, a recorded OAuth token request looks like this:

```json
"postData": {
    "text": "grant_type=client_credentials&client_id=my-app&client_secret=%5BREDACTED%5D",
    "mimeType": "application/x-www-form-urlencoded"
}
```

Requests are compared with their secrets masked too,
so they still match when replayed with real credentials.
The defaults can be extended or trimmed:

```yaml
# config/packages/http_client.yaml
when@test:
    http_client:
        recorder:
            redact: ['X-Custom-Secret', 'nonce']
            redact_except: ['code']
```

When you mask a field that changes on every request (like a `nonce` or a timestamp),
it's also excluded from matching.
For full control, the `redactor` option takes the ID of a service
implementing `RedactorInterface`.

### The details

Requests are matched on their method, URL and body,
and repeated requests are replayed in the order they were recorded,
so sequences like polling an API until a job finishes also work.
Some responses, like errors, cannot be recorded:
for those, fall back to mocking them.

imenezzine explained the problem, the solution, how to use it,
the drawbacks and the advantages. Perfect delivery 👌
