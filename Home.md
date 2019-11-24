<!-- MarkdownTOC autolink="true" -->

- [Introduction](#introduction)
    - [Coding approach](#coding-approach)
- [Constructing an example project](#constructing-an-example-project)
- [Concepts](#concepts)
    - [TableSet](#tableset)
    - [Boostrappers](#boostrappers)
    - [Transparent persistence](#transparent-persistence)
    - [Test base classes and boilerplate](#test-base-classes-and-boilerplate)
    - [Performance myths](#performance-myths)

<!-- /MarkdownTOC -->

# Introduction

dm is a set of base classes and an approach for coding domain models in Java with (usually) JPA.  It aims to get database code out of your model (mostly), and to make model integrity _inherent_, rather than enforced.  These aims are complementary; database coding is intrinsically lacking in encapsulation, which makes integrity something you need to worry about with every line code.

## Coding approach

The mechanism for doing this is to use a collection metaphor with cascading, so we can code to a model that's persisted to a database in pretty much the same way as we code to an in-memory model.  This leads to some differences when compared to more usual persistence code:

* No DAOs - all data lives in collections
* No "save" - add to collections instead
* No "delete" - remove from collections instead
* Very restricted use of constructors - collections are responsible for instantiating validated, consistent domain objects.
* Validated operations rather than entities - an entity might be valid for one operation, but invalid for another.

All of this while still allowing direct to database coding when needed.

# Constructing an example project

See [this guide](./example_project/home.md) for a step-by-step walkthough of coding a dm project from scratch

# Concepts

## TableSet

A core concept of dm is that all entities belong to collections, and the collection transparently manages persistence concerns.  JPA provides that for free on the child side of a parent-child relationship with its cascading.  On the parent side, we have a class called TableSet, which provides the same transparent persistence where there's no cascade (because there's nothing to cascade _from_).  The conceptual model is that of a Java collection backed by a database table.

TableSet is the closest thing to a DAO we have.  It's the one place where'll you'll see classic "save" and "delete" methods.

The model root collections aren't automatically turned into TableSets.  You have to do that explicitly, and that's the job of a bootstrapper.  Why not do it automatically?  Because another core concept is that the model can be used without the database.  More on that later.

## Boostrappers

The idea of a bootstrapper is that the model starts out as pure structure, and if it needs any initial data we have to provide it after instantiation.  
This mechanism isn't really meant for provisioning or setting up fixtures, although you could use it that way.  Think of it more as ensuring preconditions are met.  

A common use case is where system-level enums are stored as records in the database - things like status codes.  These rarely change, but structurally they are dynamic data and must be created.  The bootstrapper can do that.

The other common use case is to connect the model's root collections to their backing tables by injecting TableSets.

If you have no need for bootstrapping, use the null bootstrapper as above.

## Transparent persistence

## Test base classes and boilerplate

The test classes make heavy use of the template method pattern.  Exercising the persistence layer is pretty much the same for most entities, so it makes sense to abstract away the boilerplate and just override the bits you want to vary.  However, there are a couple of tensions operating here.

The first is that over-abstracting makes code hard to understand, but over-repeating makes code error-prone.  We've tried to strike a balance.  For root objects with natural keys, extending TextKeyCollectionPersistenceTests is a clear win - you write one function and get a dozen tests, enough to make sure your persistence mapping is basically working.  For child objects with natural keys, extending BaseChildObjectPersistenceTests is less clear, but still a win.  You write five two or three line functions, and get your dozen tests.

For association objects and/or objects with no natural key, the benefit is less clear.  The base class still provides a lot of useful code, but the test classes are no longer straightforward to read.  To me, it's pretty much a coin toss between going ahead and extending the base classes, or just using them as an example for  writing a standalone class.

The second tension is a consequence of the Java type model, particularly the limitations of generics and annotations.  While it's very easy to say in English "every test class needs a copy of the correct Model subclass", or "every test class needs to reference the Spring configuration", it's difficult to express that cleanly in Java.  So in this case the boilerplate is the lesser of two evils, and we just have to repeat that code all over the place.

## Performance myths

Hibernate is slow.  Everyone knows that, right?

Kind of.  Hibernate is slow and is a bad choice for bulk operations.  Hibernate is also not the best choice for extremely high throughput or very difficult optimization problems.  For the 99.9% of database traffic that doesn't fall into those categories, I'll go out on a limb and claim that Hibernate is _usually_ faster than hand-coded SQL, for a few different reasons:

- Hibernate queries are cached within the session.  Most handwritten code that is well encapsulated ends up doing repetitive querying, i.e. it's too hard to pass around every result we might need into every submodule.  With Hibernate, those repeat queries hit the cache and are essentially free.  This is not just faster, but it encourages clean module boundaries.  It also encourages you _not_ to write your own caching layer, which IME is a never-ending source of bugs.
- Hibernate queries are _simple_.  People get bent out of shape about Hibernate doing extra queries (the N+1 query problem), and indeed that is a problem for bulk operations.  However, a system that  does lots of simple queries scales more predictably than a system with a few "hand-tuned" megaqueries.  And when the megaquery system hits the scale wall, get ready for months or years of troubleshooting, and probably a rewrite towards doing a larger number of simpler queries.
- With a well-factored domain model, most queries don't deal with a lot of data.  How many line items are there on an order?  How many employees in a department?  Probably not a billion.  The sweet spot for a domain model is navigating this sort of "human-scale" set - _not_ data crunching, _not_ reporting - and for this scale the difference between bog-standard JPA/Hibernate and hand-crafted JDBC code is imperceptible.
- Hand-crafted queries are still Hibernate code!  You always have that escape hatch, with a graceful degradation path that looks something like: tuning fetch strategies -> extra lazy collections -> Criteria queries -> HQL queries -> SQL queries -> stored procedures.  This gets you out of jail for the 1% of queries that need it.  If you find yourself doing this a lot, though, something is wrong - unsuitable problem domain, bad modelling, or maybe just unnecessary optimization.