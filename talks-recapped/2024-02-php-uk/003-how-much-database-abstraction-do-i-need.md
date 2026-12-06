# How much database abstraction do I need?

> **Talk Abstract**
>
> SQL databases are an important part of many web applications.
> But what's the best way to interact with such a database?
> Do I use hand-crafted SQL statements everywhere in order to always remain in
> control?
> Or do I use an ORM, so I don't need to repeat myself too often and to remain
> compatible with multiple SQL databases?
>
> We will take a deep dive into the Doctrine libraries ORM and DBAL as well as
> native PHP extensions and compare them with our use cases in mind.

Speaker: Alexander M. Turek (derrabus)
* [Video](https://www.youtube.com/watch?v=qScVFyOGL_Y)
* [🐙 github](https://github.com/derrabus)
* [🦣 mastodon](https://phpc.social/@derrabus)

## Recap

The Doctrine talk of the decade IMHO, from its core developer:
stop using it where it doesn't make sense!

### Three layers

1. **Doctrine ORM**: maps the content of a relational database to PHP objects
2. **Doctrine DBAL**, the DataBase Abstraction Layer, sitting below the ORM:
   ask the Entity Manager for its connection, and that's what you get
3. **native extensions** for your favourite database,
   usually C extensions compiled into PHP

### What the ORM does for us

The mapping is configured with metadata (e.g. attributes).

Thanks to typed properties, column types are now inferred for common types:

```php
#[ORM\Entity]
#[ORM\Table(name: 'persons')]
class Person
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    public ?int $id = null;

    #[ORM\Column(length: 255)]
    public string $name;

    #[ORM\Column(name: 'alive')]
    public bool $isAlive = true;
}
```

With the ORM (and the DBAL underneath), you get the right `CREATE TABLE`
for whatever database you're using:
SQLite for tests and MySQL in production,
or software that can be deployed on MySQL, PostgreSQL, DB2, etc.

derrabus then describes the ORM as "SQL for people who hate SQL":

* **create**: `persist()` a new object, then `flush()`,
  which issues the `INSERT` (and populates the auto increment ID)
* **read**: `find(Person::class, 1)` selects every mapped column
  with a primary key lookup, returning the object or `null`
* **update**: change a property, then `flush()`.
  Note that you don't flush a specific entity:
  the Entity Manager tracks every object it knows about
  (persisted or loaded), and on flush it iterates over all of them
  to find changes. With a lot of objects, this can become a problem
* **DQL**, the Doctrine Query Language: SQL written against classes
  and properties instead of tables and columns, with PHP values
  (like booleans, which most databases don't know about).
  It's compiled to SQL, and cached, so the compilation costs next to nothing
* **associations**: foreign keys mapped as relations between objects,
  for example a many to many between movies and actors

```php
$movies = $entityManager
    ->createQuery('SELECT m FROM App\Entity\Movie m WHERE m.year > :year')
    ->setParameter('year', 1990)
    ->getResult();

foreach ($movies as $movie) {
    foreach ($movie->actors as $actor) { // one query per movie!
        // ...
    }
}
```

Associations are hydrated as lazy collections:
they're only queried once you iterate over them.

Loop over movies and their actors, and you get the classic N+1 problem, hidden from you.

Mitigate it with an explicit join (`JOIN m.actors a` and `SELECT m, a`),
or by configuring the association as eager.

But it's something you need to know.

### Where the ORM shines

* **type safe data access**: database drivers mostly return strings,
  and a date string's format depends on the database
  (and on Oracle, on its configuration and locale).
  With the ORM, you get a `DateTime` or `DateTimeImmutable` instead
* **CRUD operations**: create, retrieve one or many, update, delete
* **rapid application development**: with Symfony Forms, you can make an entity
  editable in a matter of minutes, with API Platform you can expose it
  as a REST API, and with EasyAdmin you can generate a back office
  for the whole database.
  Great for prototyping and bootstrapping,
  and you can replace them with your own code once you have stronger opinions
* **portable entity models**: few applications need to run on several databases,
  but the authors of third party libraries like the ones above
  don't have to care which database you're using,
  and derrabus sees that as something only the ORM offers

### Where it gets in the way

Spot the trap:

```php
foreach (readCsv('persons.csv') as $row) {
    $entityManager->persist(Person::fromCsv($row));
}

$entityManager->flush();
```

With 10 or 200 rows, this works fine.

With a 2 TB file, every object stays in memory until the final flush.

To mitigate this, people usually flush every 100 records,
and very importantly clear the Entity Manager,
so it forgets everything it has seen so far
(otherwise it would keep tracking all the persisted objects for changes):

```php
foreach (readCsv('persons.csv') as $i => $row) {
    $entityManager->persist(Person::fromCsv($row));

    if (0 === ($i + 1) % 100) {
        $entityManager->flush();
        $entityManager->clear();
    }
}

$entityManager->flush();
$entityManager->clear();
```

derrabus's point is that to keep an application
that uses the ORM extensively fast and with a low memory profile,
you can't use it as a black box.

You need to know which operation triggers what on the database
and in memory, and you might need extra tooling:
the Symfony profiler to list the queries of a request (spotting N+1 problems),
and a real profiler like Blackfire or Tideways for memory usage.

### The 80/20 problem

You might find that the ORM works well for 80% of your use cases,
and is a pain for the remaining 20%.

And do you need everything it does?

Third party libraries need full database portability,
but most teams pick MySQL at the start of a project,
and keep using MySQL until the application is sunset.

### Strategic stack architecture

What many projects do:

1. the team uses the ORM for everything, because it's there
2. the application gets slow and out of control, so they blame the ORM
3. they throw the ORM out, in favour of the DBAL
4. but they still want objects for their business logic,
   so they end up writing their own mapping logic: their own ORM

Mapping database content to objects is a solved problem:
if you don't like Doctrine ORM, use another library, but don't reinvent it.

Write your own ORM once in a pet project, to learn how it works
(same for web frameworks), but don't deploy it to production.

Instead, use each layer when it's helpful,
and bypass it when it gets in the way.

derrabus encourages it, and Doctrine gives you access to each layer:

```php
// plain SQL, through the DBAL
$connection = $entityManager->getConnection();

// mysqli, PDO, an SQL Server resource, etc
$native = $connection->getNativeConnection();
```

Use the level of abstraction you find helpful for each use case.

### The DBAL

Native database extensions were designed in the PHP 3, 4 or 5 days,
and can't be changed without breaking applications.
Each of them has strong opinions on method names
and on how to write prepared statements,
which makes them ugly to use.
With the DBAL, all of this is normalized:

* **a unified interface**: the same connection, statement and result classes,
  whatever the database. With methods like `fetchAssociative()`,
  you know from the name what you get,
  instead of passing an obscure fetch mode flag
  (and static analyzers understand it too)
* **prepared statements**: placeholders are converted to the syntax
  your database wants, and named parameters are emulated when unsupported
* **types**: converting PHP values to what the database expects and back,
  like booleans (`1`/`0` on MySQL, `t`/`f` on PostgreSQL) or dates

```php
$connection->executeStatement(
    'UPDATE persons SET alive = ?, updated_at = ? WHERE id = ?',
    [false, new \DateTimeImmutable(), 1],
    [Types::BOOLEAN, Types::DATETIME_IMMUTABLE, Types::INTEGER],
);
```

* **schema management**: declare a schema as an object graph
  (tables, columns, types, options) and deploy it,
  since DDL statements differ a lot between SQL dialects.
  Two schemas can be diffed into `CREATE TABLE` and `ALTER TABLE` statements,
  and that's how, with Doctrine Migrations, your entities get compared
  with the deployed database
* **query builder**: build queries programmatically,
  and conditionally add `WHERE` clauses or joins
  (e.g. for a filterable table in your front end),
  instead of concatenating strings

### Middleware

The wrapper objects (connection, statement, result) are mirrored by driver
specific ones (MySQL, MySQL through PDO, DB2, etc).
A couple of years ago, a middleware layer was added in between,
with the same interface as the driver layer,
to intercept every call. Use cases:

* the Symfony profiler's SQL log is a middleware sniffing every query
* dynamic connection settings: in one project,
  the encrypted database password came from some other data source
  ("don't ask"), and a middleware added the decrypted password
  when opening the connection, without ever writing it to disk
* running queries on connect,
  like registering PHP functions as SQLite functions
* normalizing the casing of result columns
  (on Oracle, they're all upper cased, for some reason)

### Native extensions

When the DBAL is too abstract (e.g. you need a feature it has no abstraction for),
go one level deeper.
Supported: mysqli, pgsql, sqlsrv, oci8, sqlite3 and ibm_db2,
plus PDO drivers for all of them except DB2 (the PDO DB2 driver is broken).

So next time you have to choose between the ORM and the DBAL,
remember that you can use both in the same application.

### DBAL 4 and ORM 3

In both new major releases, the maintainers slimmed the libraries down,
to "make everybody already using Doctrine a bit angry".

DBAL 4:

* Doctrine Cache removed, in favour of PSR-6
  (every framework has its favourite implementation,
  and adapters were added in all Doctrine libraries beforehand)
* `array` and `object` types removed: storing serialized PHP in the database
  is a bad idea (the custom types API is still there,
  but they "shouldn't hand you the gun")
* PHP 7 support dropped, so constants became enums
* transaction methods now return `void`:
  on failure you always get an exception, so there's no boolean to check
* nested transactions without savepoints removed:
  rolling back the inner one silently did nothing
* the event system removed, made redundant by middlewares

ORM 3, the first major release in about 12 years:

* Doctrine Annotations removed, now that PHP has attributes
  (with Rector, you can rewrite them automatically,
  which is why the maintainers felt they could remove them)
* Doctrine Cache, PHP 7 support and `doctrine/common` removed
* YAML mapping removed: use XML or attributes
* partial flushes and partial clears removed:
  they didn't work the way people believed, and added a lot of complexity.
  If that's a problem for you, open an issue

### Q&A

* **Can an entity model be reverse engineered from an existing database?**
  The code generators were removed: nobody ever got entities generated
  exactly the way they wanted, so people wrote their own anyway.
  Instead, use the DBAL schema manager to read the schema,
  and write your own generator from it
* **Is Doctrine Cache the result set cache, now using PSR-6?**
  Yes, and it was also used for the metadata cache and the DQL to SQL cache.
  With PSR-6 and good libraries like Symfony Cache around,
  a small team prefers to focus on what it's really good at
