<!-- MarkdownTOC autolink="true" -->

- [Intro](#intro)
    - [Example domain](#example-domain)
- [Example project construction](#example-project-construction)
    - [AspectJ](#aspectj)
    - [Build system](#build-system)
    - [Dependencies](#dependencies)
    - [Package structure](#package-structure)
- [Initial implementation](#initial-implementation)
    - [Extend the Model object](#extend-the-model-object)
    - [Extend the Spring configuration](#extend-the-spring-configuration)
    - [Database configuration](#database-configuration)
    - [Minimal model](#minimal-model)
    - [Add a bootstrapper](#add-a-bootstrapper)
    - [Test the new entity and manager](#test-the-new-entity-and-manager)

<!-- /MarkdownTOC -->

# Intro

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
    compile 'au.id.lagod:dmbase:${dmVersion}'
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
    
    // Tell Hibernate where to find our entities
    @Override
    protected String[] getPackagesToScan() {
        return new String[] { "au.id.lagod.dmexample.model.**.*" };
    }
    

}
```

We've used the provided NullBootstrap here, which is a bootstrapper that does nothing.  We'll talk more about bootstrappers later on once we have a minimal model to bootstrap.

## Database configuration

The dmpersistence project is very explicitly set up as a Spring 5/Hibernate 5 project.  Database connection properties are controlled by system properties:

* db.user
* db.password
* dburl - the full jdbc connection string
* driver - fully qualified classname of the driver to use

The first three are mandatory, the last one defaults to jTDS ((i.e. Microsoft SQL Server).

There are a bunch of ways to select and set system properties.  We're going to put them into our build file, but only for the test target.  The assumption is that we'll compile our model into a library that will be used by other projects and those projects will define the database settings they want.

```groovy
test {
  systemProperty "db.user", ""
  systemProperty "db.password", ""
  systemProperty "dburl", "jdbc:derby:memory:myDb;create=true"
  systemProperty "driver", "org.apache.derby.jdbc.EmbeddedDriver"
}
```

We're using an embedded, in-memory database with auto-created schema, just for demo purposes.  A real database setup would be quite different to this.

Hibernate  properties can be set by dropping a hibernate.properties file into the classpath.  Again, test only, so downstream projects can define their own properties.

## Minimal model

We'll start with the customer object, which is the top level aggregate root in the system.  We extend the BaseDomainObject class:

```java
package au.id.lagod.dmexample.model.customer;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;
import javax.validation.constraints.Size;

import org.hibernate.validator.constraints.NotBlank;

import au.id.lagod.dm.base.BaseDomainObject;
import au.id.lagod.dm.base.TextKey;

@Entity
@Table(name="customers")
public class Customer extends BaseDomainObject {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")            protected Long id;
    
    @Column(name="name", length = 255)
    @NotBlank @Size(max=255)                                            protected String name;
    
    @TextKey
    @Column(name="code", length = 20)
    @NotBlank @Size(max=20)                                             protected String code;

    protected Customer() {}
    
    protected Customer(String code) {
        this.name = code;
        this.code = code;
    }
    
    @Override
    public Long getId() {
        return id;
    }
    
    public String getName() { return name; }
    public String getCode() { return code; }

}
```
This is all pretty standard JPA, except for the @TextKey annotation.  @TextKey denotes the natural key for the entity.  It turns out it's incredibly useful (as well as being good practice) to have a natural key.  It's not required, but if it's there the dm code can do all sorts of extra work for you.

We always need a manager, which is like a souped-up collection.  For that we extend the DomainObjectCollectionManager class:

```java
package au.id.lagod.dmexample.model.customer;

import au.id.lagod.dm.base.DomainObjectCollectionManager;

public class CustomerManager extends DomainObjectCollectionManager<Customer> {

    @Override
    protected Customer instantiate(String name) {
        return new Customer(name);
    }

    @Override
    public Class<Customer> getManagedObjectClass() {
        return Customer.class;
    }

}
```
We can fill this out with domain logic later.  For now, the superclass takes care of all the collection management.

Finally, because this is a root collection, we need to make it accessible via the model:

```java
public class ExampleModel extends au.id.lagod.dm.collections.Model {
    
    private CustomerManager customers = new CustomerManager();

    public CustomerManager getCustomers() {
        return customers;
    }

}
```


## Add a bootstrapper

Now we need to add a bootstrapper to connect our customer collection (aka manager) to the customer table:

```java
package au.id.lagod.dmexample.config;

import org.hibernate.SessionFactory;

import au.id.lagod.dm.collections.Model;
import au.id.lagod.dm.config.Bootstrapper;
import au.id.lagod.dm.persistence.TableSet;
import au.id.lagod.dmexample.model.ExampleModel;
import au.id.lagod.dmexample.model.customer.Customer;

public class InMemoryBootstrapper extends Bootstrapper {

    private SessionFactory sf;

    public InMemoryBootstrapper(SessionFactory sf) {
        this.sf = sf;
    }


    @Override
    protected void doBootstrap(Model model) {
        ExampleModel dmModel = (ExampleModel) model;
        dmModel.getCustomers().setCollection(new TableSet<Customer>(sf, Customer.class));
    }

}
```

Essentially this is is saying to the customer manager "as your backing collection, use this TableSet, which itself is backed by the database".

And then we modify our model configuration to use that bootstrapper:

```java
public class AppConfig extends au.id.lagod.dm.persistence.config.AppConfig {
    
    @Bean(name="model")
    public ExampleModel getModel(SessionFactory sf) {
        return ExampleModel.getModel(new InMemoryBootstrapper(sf));
    }
    

}
```

## Test the new entity and manager

Our model classes have a known structure, because they derive from the dm base classes.  That makes it easy to provide test base classes as well, which we can extend to create the test class for an entity:

```java
package au.id.lagod.dmexample.model;


import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.ContextConfiguration;

import au.id.lagod.dm.base.DomainObjectCollectionManager;
import au.id.lagod.dm.test.TextKeyCollectionPersistenceTests;
import au.id.lagod.dmexample.model.customer.Customer;

@ContextConfiguration(classes = {au.id.lagod.dmexample.config.AppConfig.class})
public class CustomerTest extends TextKeyCollectionPersistenceTests<Customer>{
    @Autowired
    protected ExampleModel model;


    @Override
    protected DomainObjectCollectionManager<Customer> getChildObjectManager() {
        return model.getCustomers();
    }

}
```

Once we've implemented a way to get the collection manager, the test base class can a set of ten basic tests for operations like "get" and "delete".  To this we'd normally add domain specific tests.