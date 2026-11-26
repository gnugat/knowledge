# The Hidden Cost of `return new Response()`

> **Talk Abstract**
>
> Most Symfony applications buffer everything: Doctrine results, serialized
> objects, JSON, exports.
> They build the entire response, then send it.
> This works fine, until it doesn't: memory spikes, time-to-first-byte creeps up,
> and exports start dying in production.
>
> LLMs make the problem impossible to ignore.
> When a model takes several seconds to answer, waiting for the return means
> staring at a spinner the whole time.
> Streaming isn't a back-end optimization anymore.
> It's the foundation modern user experience is built on.
>
> In this talk, we tear down an assumption baked into most Symfony apps: that a
> response has to be fully built before it's sent.
> We'll rethink the data flow end to end: StreamedResponse, incremental JSON
> encoding with the JsonStreamer component, iterable Doctrine data sources,
> Server-Sent Events, and EventStreamResponse for real time.
>
> You'll walk away knowing how to stream data as it's produced, power live
> interfaces, generate exports of several million rows, and keep memory flat,
> using tools already sitting in Symfony.

Speaker: Mathias Arlaud (matarld)
* [🐙 github](https://github.com/mtarld)
* [New in Symfony 7.3: JsonStreamer Component](https://symfony.com/blog/new-in-symfony-7-3-jsonstreamer-component)
* [New in Symfony 8.1: Serialize Attribute](https://symfony.com/blog/new-in-symfony-8-1-serialize-attribute)
* [Pull request #66804: streaming in the `Serialize` attribute (8.2)](https://github.com/symfony/symfony/pull/66804)

## Recap

Streaming responses are awesome:
make sure to think about them when it makes sense.

The code samples below come from the "New in Symfony" articles
and the pull request linked above.

### One big chunk

You wouldn't iterate through all results and then return them in one big chunk,
would you?
Yet that's what's often done: getting all the rows from the database,
concatenating them into a big string, and returning it in one response.

![You wouldn't iterate through all results and then return them in one big chunk, would you? Here that's what's done: getting all the rows from the database, concatenating in a big string and returning it in one response](./012-the-hidden-cost-of-return-new-response/00-big-chunk.jpg "You wouldn't iterate through all results and then return them in one big chunk, would you? Here that's what's done: getting all the rows from the database, concatenating in a big string and returning it in one response")

*You wouldn't iterate through all results and then return them in one big chunk, would you? Here that's what's done: getting all the rows from the database, concatenating in a big string and returning it in one response*

Concatenating strings can only bring you so far:
it piles on memory, until there's not enough RAM to hold it all.

![The problem with the previous approach is that it piles on memory, until there's not enough RAM to hold it all](./012-the-hidden-cost-of-return-new-response/01-memory.jpg "The problem with the previous approach is that it piles on memory, until there's not enough RAM to hold it all")

*The problem with the previous approach is that it piles on memory, until there's not enough RAM to hold it all*

### Streaming, step by step

The first step is to use `yield`, but that's not enough:
Doctrine and the Response are blocking us.
`StreamedResponse` fixes the latter,
but JSON isn't as easy: you have to format the data (e.g. dates),
think about the trailing comma, etc.

### JsonStreamer (Symfony 7.3)

That's what the JsonStreamer component, introduced in Symfony 7.3, is for:
blazing-fast JSON encoding with minimal memory usage,
using PHP generators internally so the JSON is streamed as it's encoded
(in the Symfony benchmarks, 10x faster and 50% less memory than the Serializer
for 10,000 objects).

Annotate a DTO with `#[JsonStreamable]`:

```php
use Symfony\Component\JsonStreamer\Attribute\JsonStreamable;

#[JsonStreamable]
class User
{
    public string $name;
    public int $age;
    public string $email;
}
```

Then describe the type of the data with the TypeInfo component,
and hand the stream writer's output to a `StreamedResponse`:

```php
use Symfony\Component\HttpFoundation\StreamedResponse;
use Symfony\Component\JsonStreamer\StreamWriterInterface;
use Symfony\Component\TypeInfo\Type;

class UserController
{
    public function retrieveUsers(
        StreamWriterInterface $jsonStreamWriter,
        UserRepository $userRepository,
    ): StreamedResponse {
        $users = $userRepository->findAll();
        $type = Type::list(Type::object(User::class));

        return new StreamedResponse($jsonStreamWriter->write($users, $type));
    }
}
```

See [New in Symfony 7.3: JsonStreamer Component](https://symfony.com/blog/new-in-symfony-7-3-jsonstreamer-component).

### The `#[Serialize]` attribute (Symfony 8.1)

Symfony 8.1 removed the serializer boilerplate from controllers:
put `#[Serialize]` on the controller, return an object instead of a `Response`,
and Symfony serializes it in the request format (JSON by default),
sets the `Content-Type` header and builds the response:

```php
use Symfony\Component\HttpKernel\Attribute\Serialize;

final readonly class GetUserController
{
    #[Serialize]
    public function __invoke(): User
    {
        return new User(1, 'Jane Smith', '...');
    }
}
```

The status code, headers and serialization context can be customized too:
`#[Serialize(code: 201, headers: [...], context: [...])]`.

See [New in Symfony 8.1: Serialize Attribute](https://symfony.com/blog/new-in-symfony-8-1-serialize-attribute).

### Streaming with `#[Serialize]` (Symfony 8.2)

In Symfony 8.2, with JsonStreamer, it becomes easy:
use the `Serialize` attribute with the `stream` argument set to `true`, and a DTO.
The value returned by the controller is written as JSON by JsonStreamer,
in a `StreamedResponse`:

```php
#[Serialize(map: TalkResource::class, stream: true)]
public function talks(Conference $conference, ProposalRepository $proposals): iterable
{
    return $proposals->findAcceptedForConference($conference->slug);
}
```

With `map`, the stream writer gets `list<TalkResource>`
(or `TalkResource` for a single object).
Without it, the type is read from the controller's return type,
including its `@return` annotation.
Gotcha: use `list<Talk>` there, as `iterable<Talk>` is written as a JSON object
(its keys could be strings).
Formats other than JSON get a `415 Unsupported Media Type`.

In the controller, fetch one row at a time using `toIterable()`
and `yield` each row:
the Serializer transforms it into the correct format
and uses a streaming response.
Don't forget to call `detach()` on the Entity Manager inside the loop,
to prevent Doctrine ORM from eating all the memory
(there's already a shortage of RAM, come on Doctrine, play nice!).

Something along these lines
(my own sketch of the slide, not code from the talk):

```php
/** @return list<UserResource> */
#[Serialize(stream: true)]
public function users(EntityManagerInterface $entityManager): iterable
{
    $query = $entityManager->createQuery('SELECT u FROM App\Entity\User u');

    foreach ($query->toIterable() as $user) {
        yield UserResource::fromEntity($user);

        $entityManager->detach($user);
    }
}
```

See [pull request #66804](https://github.com/symfony/symfony/pull/66804).

![In Symfony 8.2 it's now possible to make use of the Serialize attribute with argument stream set to true, and a DTO. So in the controller method, we can fetch one row at a time using toIterable, and for each row we yield the row. The Serializer will then transform it in the correct format and use a streaming response. Don't forget inside the foreach loop to also call detach() on the Entity Manager, to prevent Doctrine ORM from eating all the memory (there's already a shortage of RAM, come on Doctrine! play nice!)](./012-the-hidden-cost-of-return-new-response/02-streaming.jpg "In Symfony 8.2 it's now possible to make use of the Serialize attribute with argument stream set to true, and a DTO. So in the controller method, we can fetch one row at a time using toIterable, and for each row we yield the row. The Serializer will then transform it in the correct format and use a streaming response. Don't forget inside the foreach loop to also call detach() on the Entity Manager, to prevent Doctrine ORM from eating all the memory (there's already a shortage of RAM, come on Doctrine! play nice!)")

*In Symfony 8.2 it's now possible to make use of the Serialize attribute with argument stream set to true, and a DTO. So in the controller method, we can fetch one row at a time using toIterable, and for each row we yield the row. The Serializer will then transform it in the correct format and use a streaming response. Don't forget inside the foreach loop to also call detach() on the Entity Manager, to prevent Doctrine ORM from eating all the memory (there's already a shortage of RAM, come on Doctrine! play nice!)*

I absolutely loved the delivery,
the talk was very informative and entertaining.
Couldn't stop nodding all along.
