Welcome to the dm wiki!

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