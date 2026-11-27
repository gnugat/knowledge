# PHP’s Type System Dissected

> **Talk Abstract**
>
> PHP has a type system, and it has quietly become one of the more interesting
> ones among dynamic languages.
> It grew by accretion over two decades: scalar types, nullable types, union and
> intersection types, never, true, and a notion of subtyping built on Liskov's
> Substitution Principle.
>
> This talk starts from the formal question of what a type system actually is,
> then uses that vocabulary to explain PHP's.
> Why LSP is the rule that governs subtyping, what variance means for the
> signatures you write every day, and where PHP's system is genuinely sound as
> opposed to pragmatically compromised.
>
> We finish by looking forward: what PHP's type system could still gain, what each
> addition would cost, and what is realistically on the table.
> And there's a practical reason to care right now.
> Types are the clearest signal a codebase gives a model about what it may do, so
> knowing what they actually guarantee is worth more than it was two years ago.

Speaker: Gina Banyard (Girgias)
* [🐙 github](https://github.com/Girgias)
* [🦣 mastodon](https://phpc.social/@Girgias)

## Recap

How PHP types work at a low level, what we have, what was added,
and what we could add in the future, by the legendary Girgias.

### The PHP type universe

The PHP type universe is made of groups:
countable and traversable, object, null, never, int, float, array and mixed.

![All the PHP types, and which group they belong to: countable and traversable, object, null, never, int, float, array, mixed](./037-phps-type-system-dissected/00-universe.jpg "All the PHP types, and which group they belong to: countable and traversable, object, null, never, int, float, array, mixed")

*All the PHP types, and which group they belong to: countable and traversable, object, null, never, int, float, array, mixed*

### Zval is not z-evil

Every PHP variable is a `zval_struct` in the C source code.
It has a value (`zend_value`) and a `type_info`, an unsigned 32 bit integer,
with constants enumerating the different types: 1 is NULL, 2 is FALSE, etc.

![Every PHP variable is a zval_struct in the C source code. It has a value (zend_value) and a type_info which is an unsigned 32 bit integer, with constants that enumerate the different ones: 1 is NULL, 2 is FALSE, etc](./037-phps-type-system-dissected/01-zval.jpg "Every PHP variable is a zval_struct in the C source code. It has a value (zend_value) and a type_info which is an unsigned 32 bit integer, with constants that enumerate the different ones: 1 is NULL, 2 is FALSE, etc")

*Every PHP variable is a zval\_struct in the C source code. It has a value (zend\_value) and a type\_info which is an unsigned 32 bit integer, with constants that enumerate the different ones: 1 is NULL, 2 is FALSE, etc*

### Scary maths, explained with PHP

There were some very scary maths slides, used to explain union types,
which were then explained very clearly, with some PHP code.

![There were some very scary maths slides (here to explain Union Types)](./037-phps-type-system-dissected/02-maths.jpg "There were some very scary maths slides (here to explain Union Types)")

*There were some very scary maths slides (here to explain Union Types)*

![The scary maths were then explained very clearly, with even some PHP code](./037-phps-type-system-dissected/03-maths-php.jpg "The scary maths were then explained very clearly, with even some PHP code")

*The scary maths were then explained very clearly, with even some PHP code*

### The future

Function types would be better than `callable` as a type.
And who needs generics? (We do.)

I can only greatly recommend ANY of Girgias' talks,
some are available on YouTube
[like this one](https://www.youtube.com/watch?v=SNAvq0y9DnU).
