<!-- MarkdownTOC autolink="true" -->

- [Introduction](#introduction)
    - [Coding approach](#coding-approach)
    - [Example domain](#example-domain)
- [Example project construction](#example-project-construction)
    - [AspectJ](#aspectj)
    - [Build system](#build-system)
    - [Dependencies](#dependencies)
    - [Package structure](#package-structure)
- [Initial implementation](#initial-implementation)
    - [Extend the Model object](#extend-the-model-object)
    - [Extend the Spring configuration](#extend-the-spring-configuration)
    - [Add a bootstrapper](#add-a-bootstrapper)
        - [Bootstrap example](#bootstrap-example)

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

## Example domain

The example domain we'll use is one supporting a multi-tenanted system, so the customer is the primary aggregate root.  The part of the domain we'll build out is a kind of folder permissions system - users belong to groups, which give access to folders.

# Example project construction

## AspectJ
The dm base projects are compiled with AspectJ, but it's optional for a client project.  Make it an AspectJ project if:
* You don't hate AspectJ
* You want to use any of the validators in au.id.lagod.dm.validators
* You want to use Spring declarative transactions

Otherwise a normal Java project is fine.

## Build system
I use gradle, but there are direct equivalents in Maven.

## Dependencies
If you want to write a purely in-memory domain model, you might only need dmbase.

```groovy
dependencies {
    compile 'au.id.lagod:dmpersistence:${dmVersion}'
    test 'junit:junit:4.12';
}
```

The rest of this guide assumes you want the JPA version.  Use dmpersistence for a JPA-based domain model.  dmpersistence includes dmbase.

```groovy
dependencies {
    compile 'au.id.lagod:dmpersistence:${dmVersion}'
    test 'junit:junit:4.12';
}
```

## Package structure

Whatever you like really.  At the moment I favour top level packages like:

* config: obviously
* model: where all the collections and entities go
* persistence: code that's purely for adapting the model to the database

and then other packages for non-model stuff, utilities etc.  If my domain needs xml processing (for example), I'll put generic xml utilities into an xml top-level package.  Anything non-generic, i.e. model-specific, of course goes under the model package.

Under the model top level package I tend to have a package per entity, and then subpackages per subentity etc.  This isn't hard-and-fast.  I don't want to have subpackages nested 15 deep, so generally I'll pick some key aggregate roots and pull them up to the model package level.  

The main thing is to have packages with some meaning to the domain, like "users" or "books", rather than structural packages like "entities" or "collections".  If packages have some business context, package protected visibility can be of some use, and God knows we need all the help we can get with defining visibility in Java.

# Initial implementation

## Extend the Model object

Easy:

```java
 package au.id.lagod.dmexample.model;

import au.id.lagod.dm.config.Bootstrapper;

public class Model extends au.id.lagod.dm.collections.Model {

    public static Model getModel(Bootstrapper bootstrapper) {
        Model model = new Model();
        bootstrapper.bootstrap(model);
        return model;
    }
    
}
```

Because we're going to use Spring DI, we just instantiate a new model and return it, and Spring does the singleton stuff.  If you weren't using Spring you might put some sort of singleton pattern code in here.  

We'll get into what the bootstrapper is later.

We're going to put our top level collections (aggregate roots) in here later, but first:

## Extend the Spring configuration 

Just to expose our model as a Spring bean.  Again, if you're not using Spring you'll instantiate and manage the model yourself.

```java
package au.id.lagod.dmexample.config;

import org.springframework.context.annotation.AdviceMode;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.aspectj.EnableSpringConfigured;
import org.springframework.transaction.annotation.EnableTransactionManagement;

import au.id.lagod.dm.config.NullBootstrap;
import au.id.lagod.dmexample.model.Model;

@Configuration
@EnableTransactionManagement(mode=AdviceMode.ASPECTJ)
@EnableSpringConfigured
public class AppConfig extends au.id.lagod.dm.persistence.config.AppConfig {
    
    @Bean(name="model")
    public Model getModel() {
        return Model.getModel(new NullBootstrap());
    }
    

}
```

We've used the provided NullBootstrap here, which is a bootstrapper that does nothing.  We'll talk more about bootstrappers later on once we have a minimal model to bootstrap.

## Add a bootstrapper

The idea of a bootstrapper is that the model starts out as pure structure, and if it needs any initial data we have to provide it after instantiation.  
This mechanism isn't really meant for provisioning or setting up fixtures, although you could use it that way.  Think of it more as ensuring preconditions are met.  
A common use case is where system-level enums are stored as records in the database - things like status codes.  These rarely change, but structurally they are dynamic data and must be created.  The bootstrapper can do that.

The other common use case is to connect aggregate roots to database tables.  We're used to the idea of mapping an entity to a record in a table.  This is the equivalent idea, but for collections.  JPA does a good job of mapping child collections (the many side of a one-to-many), but provides nothing for top-level collections.  The bootstrapper can do that for us as well.

If you have no need for bootstrapping, use the null bootstrapper as above.

We'll come back 

### Bootstrap example

For our bootstrap example we'll introduce a skeleton customer object to the model, and a customer status.

```java

```