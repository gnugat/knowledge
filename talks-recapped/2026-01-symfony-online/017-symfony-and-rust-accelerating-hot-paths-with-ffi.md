# Symfony and Rust: Accelerating Hot Paths with FFI

> **Talk Abstract**
> 
> I'm not going to tell you to rebuild your application in Rust. At all.
> I love Symfony (and PHP), we all do. But there are times when we hit a performance roadblock.
> Or run out of memory. Maybe even both.
> 
> In this talk, we’ll replace part of our logic with a native helper using PHP’s FFI and Rust.
> We’ll explore performance gains, show practical implementation steps, and discuss when native code makes sense.
> And finally, I’ll share a skeleton project so you can start experimenting in tonight.

[Slides](https://docs.google.com/presentation/d/11MGhIGZyv_UT5lnhPTaguGyO4y9Dn6mDJWGr3OVytl0/edit?slide=id.p#slide=id.p)
[Code Example](https://github.com/MitchelAnthony/herding-cats-bundle)

Speaker: Mitchel Vroege
* [Github profile](https://github.com/MitchelAnthony)

![Title slide](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/00-title.png)

## Recap

Mitchel Vroege doesn't want you to rewrite your Symfony application in Rust, but to _augment_ it with Rust.
Mitchel likes PHP and Symfony, but when specific parts of an application hit CPU or memory limits,
you can use PHP's Foreign Function Interface (FFI) to move those "hot paths" to native code (often Rust),
while keeping the rest of the system unchanged.

![Introduction slide 1](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/01-introduction-not-talking-about.png)
![Introduction slide 2](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/02-introduction-will-talk-about.png)

### FFI

Mitchel starts by presenting FFI as a low-friction alternative to PHP extensions.
Since PHP 7.4, with FFI, you can load shared libraries from PHP code, call C-compatible functions,
and work with native data structures directly.
Rust is a good fit, because you can compile it to a C ABI, and you get strong safety guarantees and efficient memory management.

![What is FFI slide](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/03-what-is-ffi.png)

### Rust, but when?

Mitchel spends a good part of the talk on _when_ Rust actually makes sense.
Mitchel stresses that you don't need native code for every performance issue.
You get the most out of Rust via FFI for CPU-bound workloads such as heavy calculations, large JSON parsing,
or logic that runs frequently with little or no I/O.

For I/O-bound tasks (database access, network calls), you get no benefit,
and for infrequent jobs, the added complexity and maintenance cost might not be worth it.

![When is rust ok slide](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/04-when-does-using-rust-make-sense.png)
![When is rust not ok slide](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/05-when-is-ffi-not-worth-the-hassle.png)

### Profiling first

Before reaching for Rust, Mitchel recommends finding the real bottlenecks with profiling tools.
Mitchel shows how to pinpoint slow paths and memory usage with Symfony’s built-in profiler, Xdebug, Blackfire,
and CLI profiling.
Only once you've confirmed a genuine hotspot should you consider FFI.

![Profiling slide](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/06-how-do-we-know-what-is-slow.png)

### Rust-to-C

For the implementation, Mitchel walks through a practical example:
exposing Rust functions with `extern "C"` and `#[no_mangle]`, compiling them into a shared library,
and defining matching C signatures in PHP using `FFI::cdef()`.

The Rust-to-C binding layer can feel a bit awkward to write,
especially around strings and structs,
but the setup is manageable, and you can cleanly hide it behind a Symfony service or bundle.

![Code example Rust slide](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/07-code-example-rust.png)
![Code example FFI slide](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/08-code-example-ffi.png)
![Code example PHP slide](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/09-code-example-php.png)
![Is Rust awkward to write in FFI question](./017-symfony-and-rust-accelerating-hot-paths-with-ffi/10-questions.png)

### Nuanced performance

The performance results are encouraging, with some nuance.
In the demo, after replacing a PHP implementation with Rust, Mitchel got a dramatically lower execution time,
and even cut peak memory usage by more than half.
However, in Mitchel's benchmarks, there was also a small overhead with FFI, so you should only use it on precise targets:
you need a real performance win to make up for the cost of crossing the boundary between PHP and native code.

### Conclusion

Mitchel concludes that Rust isn’t scary, that FFI is powerful,
and that you can get substantial gains, as long as you use it deliberately:
keep Symfony as the core platform, and use Rust to speed up specific problem areas.
To experiment, you can start from the ready-to-use skeleton in Mitchel's shared repository.
