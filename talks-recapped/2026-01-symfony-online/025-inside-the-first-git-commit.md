# Inside the first Git commit: powerful ideas behind a minimal start

> **Talk Abstract**
>
> In this talk, we will dissect the first Git commit by Linus Torvalds and uncover the powerful software design principles embedded in its earliest code.
> We will explore how Git's choice of data structures (like immutable content-addressed blobs and trees) laid the foundation for reliability, correctness, and performance.
>
> We will also highlight how Git is a brilliant embodiment of Unix philosophy: small, composable tools; reliance on the filesystem; text-based formats; and simplicity in interface with power in composition.
> Even in its minimal form, Git introduced key operations such as SHA-1 hashing, snapshot storage, and a filesystem-based object database that collectively reflect deep design clarity.

Speaker: Valentin Rusev
* [GitHub repository (Git reimplemented in PHP)](https://github.com/valentinboyanov/git-symfony/)
* [Slides](https://drive.google.com/file/d/16wsjl9W5Q3iMtvDqq3nRKchG-_ZnkzEQ/view)

## Recap

Valentin Rusev takes inspiration from Renaissance architects, who studied ancient Roman buildings to understand why they lasted so long.
In the same spirit, he dissects Git's very first commit, to find out why it has been the cornerstone of modern software development for over 20 years.
Linus Torvalds wrote the first commit in 10 days: 11 files and 1,244 lines of C, a small codebase that already had what it needed to grow into a revolutionary version control system.

### The origin story

Linus didn't write Git because he wanted a new toy.
In 2005, the Linux kernel team lost access to BitKeeper, their version control system at the time.
Linus Torvalds decided to write his own, with three non-negotiable goals: it must be fast, distributed, and reliable.
Notably, he prioritised correctness in the core model first; developer usability came later.

### Git is a content-addressable filesystem

Valentin's most important point is that **at its heart, Git is a content-addressable filesystem**,
and that the version control system is an application built on top of it.

In Git, snapshots are stored, rather than the deltas or diffs used by older version control systems.
Every piece of content saved in Git becomes an object, and that object's identity - its ID - is derived from the content itself via SHA-1.
If you change even one character in a file, a new object is created with a different ID, and the old object stays untouched.
That's where the integrity guarantee comes from: you cannot change the content without changing the address.

### The three building blocks

There are three simple types in Git's object model:

**Blob** - the *what*.
A Blob holds the raw content of a file: the text, the code, the binary data.
It has no name and no date - only the content, plus a header with the object type, a space, the size, a null byte, and then the binary data.

**Tree** - the *where*.
A Tree is like a directory listing: it maps file names to the Blob IDs that hold their content.
Trees can also point to other Trees, making it possible to represent an entire project's directory structure in a single root Tree.

**Commit** - the *who*, *why*, and *when*.
A Commit ties everything together to form the history.
It holds a pointer to a Tree (the snapshot of the entire project at that moment), a pointer to the previous Commit (forming the chain that is the project's history), and the author's name and message.

### The Index: the staging area

The Index - originally called the "current directory cache" (which is why the initial repository directory was `.dircache`) - is the staging area that we still use today.
It was present from the very first commit, and it is one of Git's most powerful features: with it, you have precise control over what goes into each Commit, and can craft a clean, intentional commit out of a messier working directory.

### Unix philosophy: small, composable tools

Linus Torvalds also created Linux, and he applied the Unix philosophy deeply in Git.
The first commit was a toolkit of standalone executables, each doing one job well, rather than a single monolithic program.

![Small, composable tools slide](./025-inside-the-first-git-commit/00-small-composable-tools.png)

Each original tool maps directly to a modern Git subcommand: `init-db` became `git init`, `update-cache` became `git add`, `write-tree` became `git write-tree`, `commit-tree` became `git commit-tree`, and so on.
Since these small tools could be composed, people built workflows on top of them that Linus never anticipated - including, as he mentioned in a 20th anniversary interview, many features he still does not use himself.

### Git's database is the filesystem

Another Unix idea has been in Git from day one: all objects are stored as plain files on the filesystem, inside `.dircache` (later renamed `.git`), rather than in a custom binary database.
Linus did this on purpose: you can open the `.git` folder, navigate the `objects` directory, copy files, back them up, or inspect them directly, as nothing is hidden.
The two-level directory structure under `objects/` (splitting by the first two hex characters of the SHA-1) is also a deliberate performance choice: if all objects were in a single directory, filesystem lookups would be slower.

### Demo: Git reimplemented in PHP

To make the first commit accessible without wrestling with a 20-year-old C codebase, Valentin reimplemented it in PHP using Symfony's Console and Filesystem components.
The project lives at [github.com/valentinboyanov/git-symfony](https://github.com/valentinboyanov/git-symfony/) and mirrors the original structure: a `bin/git-symfony` entry point, one Symfony Console command per original tool, and the index management logic under `src/Index`.

In the live demo, Valentin walked through the full workflow: initialise a repository (`init-db`), create a file and add it to the cache (`update-cache`), inspect the staging area (`show-diff`), create a Tree (`write-tree`), create a Commit (`commit-tree`), inspect the resulting object (`cat-file`), modify the file, stage it again, and create a second Commit that references the first as its parent, showing how the chain of history is built.

### Gall's Law in action

Valentin closes with a reflection that applies well beyond Git: the first commit is a near-perfect illustration of **Gall's Law**, according to which every complex system that works evolved from a simple system that worked.
Linus got Git's design so clear and so correct from the start that it could grow from a personal Linux kernel tool to the version control system used by virtually every software project in the world.
And the first commit is small enough that you can study it in an afternoon.
