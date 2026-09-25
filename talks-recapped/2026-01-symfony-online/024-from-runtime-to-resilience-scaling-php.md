# From Runtime to Resilience: Scaling PHP

> **Talk Abstract**
>
> Scaling PHP is about resilience and performance, not just traffic.
> This talk covers live demos of optimising the PHP runtime, tuning configs,
> and measuring FrankenPHP and PHP-FPM with tools like OpenMetrics, Grafana, and k6.
> Additionally, you'll learn to avoid design flaws, architect for scalability,
> and gain the mindset to confidently scale PHP applications.

Speaker: Paul Dragoonis
* [Video from International PHP Conference 2026](https://www.youtube.com/watch?v=o1oGWQEOclE)
* [Code (workshop repo)](https://github.com/dragoonis/symfonycon-2025-scaling)

## Recap

Hold on to your socks. Paul Dragoonis warns the audience upfront:
this talk is a five-hour workshop compressed into thirty minutes.

![From Runtime to Resilience: The Path to Scalable PHP - Paul Dragoonis, SymfonyCon 2025. "So I had the difficult task of taking four hours of content down to 35 minutes."](./024-from-runtime-to-resilience-scaling-php/01-5-hours-workshop-in-30-minutes.png)

Everything shown in the talk is available in a public GitHub repository that includes

* a sample Symfony application
* Docker setup
* Makefile targets
* Grafana dashboards
* k6 load tests
* markdown guides

Paul wants you to take it back to your company, run it, improve it, and contribute back.

### PHP runtime quick wins

According to Paul, there is no silver bullet for high-performance systems,
just lots and lots of tiny things that add up.
Paul starts with a handful of `php.ini` settings that most developers never touch.

**`zend.detect_unicode`**: when on (the default), every file gets checked for a Unicode BOM.
You need it roughly 1% of the time. Turn it off.

**`session.auto_start`**: when on (the default for most setups),
a session is opened on every request, even for API calls that have no use for one.
If sessions are stored in Redis,
that is a network round-trip just to discover the session is not needed.
Turn it off globally,
and let the framework enable sessions only for routes that actually require them.

**`realpath_cache_size`**: PHP goes to the filesystem to resolve symlinks
and relative paths, then caches the result. Give it 4 megabytes.
The disk is the slowest part of your machine, and RAM is cheap and fast.

**`disable_functions`**: a security hardening setting.
Disable functions like `pcntl_*`
and other process-manipulation calls that your application does not need.

From the workshop's production `php.ini`:

```ini
zend.detect_unicode=0
session.auto_start=Off
realpath_cache_size=4096K
realpath_cache_ttl=600

disable_functions=pcntl_alarm,pcntl_exec,pcntl_fork,pcntl_get_last_error,pcntl_getpriority,pcntl_setpriority,pcntl_signal,pcntl_signal_dispatch,pcntl_sigprocmask,pcntl_sigtimedwait,pcntl_sigwaitinfo,pcntl_wait,pcntl_waitpid,pcntl_wexitstatus,pcntl_wifexited,pcntl_wifsignaled,pcntl_wifstopped,pcntl_wstopsig,pcntl_wtermsig,posix_kill,posix_mkfifo,posix_setpgid,posix_setsid,posix_setuid
```

### Composer autoloading

Most developers know about `composer install -o`,
but they pass it on the command line and sometimes forget.
Paul recommends hardcoding the optimisation in `composer.json` so it is always active:

- **Optimised autoloader**: roughly 15% faster class loading, all the time.
- **APCu autoloader**: an extra cache layer on top of the optimised autoloader, sometimes yielding 50% faster lookups.
- **Classmap authoritative**: Composer then relies entirely on the generated classmap.

```json
{
    "config": {
        "optimize-autoloader": true
    }
}
```

### Redis: igbinary and multi-instance reads

By default, PHP's Redis extension serialises data with PHP's native format.
With **igbinary**, an open-source library, you get a compact binary serialisation format.
Compile PHP with `--enable-redis-igbinary`, turn it on, and every Redis read
and write gets faster with no code changes.

For higher availability without full replication or clustering,
Paul suggests a simple trick: configure a list of Redis instances
and write to all of them. Reads can then hit any instance.
It is not a cluster, but you get redundancy cheaply.

### PHP-FPM: tuning and monitoring

FPM spawns processes up to `max_children`, then queues.

![FPM Logic: a flowchart showing FPM checking if a process is available in the pool, picking it if yes, otherwise checking max_children and either forking a new process or waiting](./024-from-runtime-to-resilience-scaling-php/02-fpm-logic.png)

The formula for calculating `max_children` is straightforward:

> `max_children = available RAM / average memory per PHP process`

![The typical formula people use to calculate pm.max_children (the most important setting) is: pm.max_children = Total RAM available for PHP-FPM / Average memory usage per PHP process](./024-from-runtime-to-resilience-scaling-php/04-pm-max-children-formula.png)

But how do you know what your average process memory is?
Paul demonstrates a set of command-line tools to list all running FPM processes
and their memory consumption, so you can compute the average and spot outliers.

There is also an online **FPM Process Calculator**:
enter your per-process memory size and total available RAM,
and you get the FPM settings you should use.

![PHP-FPM Process Calculator website: sliders for Total RAM (4 GB), Reserved RAM (1 GB), RAM Buffer (10%), and Process size (32 MB)](./024-from-runtime-to-resilience-scaling-php/05-php-fpm-process-calculator.png)

The workshop's FPM pool configuration:

```ini
[www]
listen = 9000
pm.status_path = /fpm-status

pm = dynamic
pm.max_children = 300
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 50
pm.max_requests = 1000
```

**FPM status endpoint**: a metrics endpoint built into every FPM installation
that most developers never enable (`pm.status_path = /fpm-status`).
An **FPM exporter** can ping that endpoint and format the data as **OpenMetrics**,
the international standard for metrics export.

![OpenMetrics: the de-facto standard for transmitting cloud-native metrics at scale, with support for both text representation and Protocol Buffers](./024-from-runtime-to-resilience-scaling-php/03-open-metrics.png)

Once in OpenMetrics format, the data can be ingested by Prometheus, Grafana,
or any other popular monitoring system.

Paul's workshop repository includes a pre-built Grafana dashboard for FPM,
showing active processes, memory usage, listen queue depth, and more,
all updating in real time as k6 load tests hammer the application.

![PHP-FPM Performance Dashboard in Grafana: OPcache Hit Ratio 100%, OPcache Memory Usage 13.9%, Script Cache Usage 4.14%, OPcache Status Enabled, Memory Usage Breakdown](./024-from-runtime-to-resilience-scaling-php/08-php-fpm-dashboard.png)

### OPcache: seeing inside the box

![OPcache flowchart: PHP Script executes, checks OpCode Cache. If cached, reads from Shared Memory. If not cached, parses, compiles to OpCodes, saves to Shared Memory. Then executes via the Zend Engine and produces output.](./024-from-runtime-to-resilience-scaling-php/06-opcache.png)

OPcache has three settings that matter most:

- **`opcache.max_accelerated_files`**: the number of PHP files OPcache can hold.
    Set it well above your actual file count,
    because as your project grows with new dependencies,
    you do not want to silently hit the limit and fall off a performance cliff.
    And here is a piece of trivia: the value **must be a prime number**.
    If it is not, PHP will round it to the nearest prime, which is unnecessary computational overhead.
    Set it to a prime number above your target threshold.
- **`opcache.memory_consumption`**: how much shared memory OPcache gets.
    If you under-provision it, files get evicted and recompiled,
    and if you over-provision it, you waste RAM.
- **`opcache.interned_strings_buffer`**: caches interned strings
    (class names, method names, string constants) across all processes.

```ini
opcache.enable=1
opcache.enable_cli=1
opcache.validate_timestamps=0
opcache.revalidate_freq=0
opcache.max_accelerated_files=16087
opcache.memory_consumption=192
opcache.interned_strings_buffer=16
opcache.fast_shutdown=1
opcache.enable_file_override=1
opcache.preload_user=www-data
opcache.preload=/var/www/html/config/preload.php
```

Note the value 16087: it is a prime number, chosen to sit comfortably above the project's file count.

Paul installs an **OPcache dashboard**
(a single PHP file you can drop into production behind a VPN), with which you can see memory usage,
interned strings usage, the number of cached files, hit rates,
and whether the cache has ever restarted due to running out of space.

![OPcache Dashboard: three donut charts for Memory (201 MB total, 173 MB free), Interned strings (7.22 MB used), and Keys (16229 total, 1031 used, 672 scripts)](./024-from-runtime-to-resilience-scaling-php/07-opcache-dashboard.png)

More importantly, in the workshop repository, OPcache metrics are exported in **OpenMetrics format**,
and there's a Grafana dashboard displaying OPcache hit/miss ratios, memory consumption,
and interned strings buffer usage in real time.
If you are over-provisioning (using 32 MB out of 200 MB allocated),
now you can see it and trim accordingly.

### FrankenPHP: monitoring the new runtime

The same Symfony application runs under FrankenPHP.
The metrics endpoint lives on Caddy's admin port (2019 by default);
you just need to add the `metrics` directive to your Caddyfile:

```
{
	admin 0.0.0.0:2019
	metrics
	auto_https off

	frankenphp
}
```

Once it's exposed, you can have Prometheus scrape it, and see the data in Grafana.

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'caddy'
    metrics_path: /metrics
    static_configs:
      - targets: ['franken:2019', 'franken-worker:2019']
```

At the time of the talk, no public Grafana dashboard existed for FrankenPHP.
Paul built one for his company ByteHire and includes it in the repository
as a JSON file you can import directly.

![FrankenPHP + Caddy Grafana dashboard: showing Hits 27.6k, Misses 0.00149, Interned Strings 6.88 MB, JIT Status panels](./024-from-runtime-to-resilience-scaling-php/09-frankenphp-dashboard.png)

On it, you can see all the Caddy and FrankenPHP internals:

* request rates
* response times
* active connections
* OPcache stats

Paul asks the community to take the dashboard, improve it,
and send it back so it can become a proper open-source resource.

### FrankenPHP worker mode

In FrankenPHP's **worker mode**, the Symfony container, class autoloading,
and framework bootstrap are kept in memory across requests, rather than rebuilt for each one.
The worker Caddyfile adds a `worker` block:

```
{
	admin 0.0.0.0:2019
	metrics
	auto_https off

	frankenphp {
		num_threads 20
		max_threads auto

		worker {
			file ./public/index.php
			num 16 # 2 workers per CPU core (8 cores)
		}
	}
}
```

In the workshop, Paul runs three instances of the same application side by side:
PHP-FPM (port 8088), FrankenPHP standard (port 8080), and FrankenPHP worker (port 8081),
each with its own metrics endpoint.

He runs k6 load tests against all three,
and with the Grafana dashboards, you can compare throughput and latency directly.

![FrankenPHP Worker Performance dashboard: 1.37k requests per second, 0 Busy PHP Workers, 11.007 ms Average Response Time, 20 Total Worker Restarts](./024-from-runtime-to-resilience-scaling-php/10-frankenphp-worker-dashboard.png)

As Paul puts it, worker mode is "the fastest way to run PHP",
and now you can prove it with numbers.

### Software architecture: CQRS and projections

At some point, you can't get any more out of tuning the runtime and hardware settings,
and you need to change the architecture itself.

Paul advocates for **CQRS** (Command Query Responsibility Segregation):
separate the code that writes data from the code that reads it.
On the write side, you persist to your primary database (MySQL, PostgreSQL).
On the read side, you can serve data from a cache.

Paul relies on **double-writing**: when a command writes to the database,
it also writes to a Redis cache, as in the workshop's `AddProductCommandHandler`:

```php
#[AsMessageHandler]
final readonly class AddProductCommandHandler
{
    public function __construct(
        private ProductProjectionService $productProjectionService,
        private EntityManagerInterface $entityManager,
    ) {}

    public function __invoke(AddProductCommand $command): void
    {
        $product = new Product();
        $product->setName($command->name);
        $product->setDescription($command->description);
        $product->setPrice($command->price);

        $this->entityManager->persist($product);
        $this->entityManager->flush();

        // Double-write: update the Redis projection
        $this->productProjectionService->updateProjection($product);
    }
}
```

With **projections**, you go further.
A projection is a flat, pre-computed representation of the data needed for a specific read operation.
Instead of joining five MySQL tables at query time, you build the projection once
(when the data changes) and store it flat in Redis.
The read side does a single key lookup with no joins, no computation.

In the controller, Paul compares both, with two endpoints for the same data:

```php
// Database Read: hits MySQL
#[Route('/db', name: 'list_products_db', methods: ['GET'])]
public function listProductsDb(ProductRepository $productRepository): JsonResponse
{
    $products = $productRepository->findAll();
    return $this->json(['products' => /* ... */, 'total' => count($products)]);
}

// Projection Read: hits Redis
#[Route('/projection', name: 'list_products_redis', methods: ['GET'])]
public function listProductsRedis(): JsonResponse
{
    $envelope = $this->commandBus->dispatch(new ListProductsCommand());
    $projections = $envelope->last(HandledStamp::class)->getResult();
    return $this->json(['products' => /* ... */, 'total' => count($projections)]);
}
```

Under load, you can measure the difference,
and with igbinary-accelerated Redis, reads get dramatically faster.

### Conclusion

Throughout the talk, Paul comes back to the same principle:
**if you cannot see inside the box, you cannot measure it, and if you cannot measure it, you cannot tune it**.
In every section, from `php.ini` tweaks to OPcache dashboards to FrankenPHP Grafana panels to CQRS projections,
he shows how to see what was hidden before.

The tools are free, the workshop repository is public, and you can import the dashboards right away.
Paul wants you to take it to your company, measure your systems,
and prove to the industry that PHP is fast, scalable, and observable.

Gee, this was extremely dense, intense, and fast. It's one of the talks I got the most out of, and I definitely need to rewatch it at slower speed, while replicating the steps locally along the way.
