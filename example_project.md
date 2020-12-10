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
- [Build out the model](#build-out-the-model)
    - [Create a child collection](#create-a-child-collection)
    - [Association objects](#association-objects)
        - [A note about association schemas](#a-note-about-association-schemas)
        - [A note about package structure](#a-note-about-package-structure)
- [Advanced topics](#advanced-topics)
    - [Finders](#finders)
    - [Validation](#validation)
    - [Optimizations](#optimizations)
    - [Non-cascaded relationships](#non-cascaded-relationships)
    - [Three-way many-to-many relationships](#three-way-many-to-many-relationships)
    - [Objects without natural keys](#objects-without-natural-keys)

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

The main thing is to have packages with some meaning to the domain, like "users" or "books", rather than structural packages like "entities" or "collections".  If packages have some business context, package protected visibility can be of some use, and God knows we need all the help we can get with restricting visibility in Java.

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

Note that JPA requires a non-private no-arg constructor.

The main constructor should just set up the entity itself.  It should *not* create any relationships with other entities.  If those are needed, they should be created in the manager's create() or instantiate() methods.  The reason is that until the entity is added to its parent collection, it doesn't really "exist" in the model; it won't be persisted and relationships involving it might break when persisted.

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
    
    ...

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

We then modify our model configuration to use that bootstrapper:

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

Once we've implemented a way to get the collection manager, the test base class can generate a set of ten basic tests for operations like "get" and "delete".  To this we'd normally add domain specific tests.

# Build out the model

## Create a child collection

We'll add the group entity as a child of customer.  First the entity itself:

```java
package au.id.lagod.dmexample.model.group;

import javax.persistence.Column;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.validation.constraints.Size;

import org.hibernate.validator.constraints.NotBlank;

import au.id.lagod.dm.base.BaseDomainObject;
import au.id.lagod.dm.base.ChildDomainObject;
import au.id.lagod.dm.base.TextKey;
import au.id.lagod.dmexample.model.customer.Customer;

@Entity
@Table(name="groups")
public class Group extends BaseDomainObject implements ChildDomainObject {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")            protected Long id;
    
    @Column(name="description", length = 255)
    @NotBlank @Size(max=255)                                            protected String description;
    
    @TextKey
    @Column(name="label", length = 20)
    @NotBlank @Size(max=20)                                             protected String label;
    
    @ManyToOne
    @JoinColumn(name="customer_id")                                     protected Customer customer;

    protected Group() {}
    
    protected Group(Customer customer, String code) {
        this.customer = customer;
        this.description = code;
        this.label = code;
    }
    
    @Override
    public Long getId() {
        return id;
    }
    
    public String getDescription() { return description; }
    public String getLabel() { return label; }

    @Override
    public BaseDomainObject getParent() {
        return customer;
    }

    
}
```

Implementing the ChildDomainObject interface is mostly useful for generating tests.

Now the manager:

```java
package au.id.lagod.dmexample.model.group;

import java.util.Set;

import au.id.lagod.dm.base.DomainObjectCollectionManager;
import au.id.lagod.dmexample.model.customer.Customer;

public class GroupManager extends DomainObjectCollectionManager<Group> {
    
    private Customer customer;
    
    public GroupManager(Customer customer, Set<Group> g) {
        super(g);
        this.customer = customer;
    }

    @Override
    protected Group instantiate(String name) {
        return new Group(customer, name);
    }

    @Override
    public Class<Group> getManagedObjectClass() {
        return Group.class;
    }

}
```

Very similar to the root collection, with two differences.  

The first is the parent object, customer.  You can see that the parent/child hierarchy applies to the managers, not just the entities.  This is the collection of groups for a particular customer, and there is no collection of all groups that maps to the entire groups table.  To put it another way, a group only makes sense in the context of a customer.

The second is that we supply a backing collection in the constructor.  This is the normal mode for managers.  The root managers are different because of the bootstrapping process, but all other managers are dealing with JPA-managed collections.  This will become clearer when we put this collection into its parent entity:

```java
public class Customer extends BaseDomainObject {

    ...

    @OneToMany(cascade = CascadeType.ALL, 
            mappedBy = "customer", orphanRemoval = true)                protected Set<Group> groupSet = new HashSet<Group>();


    public GroupManager getGroups() {
        return new GroupManager(this, groupSet);
    }

}
```

JPA will manage the collection and the items in it, but then for all external access we wrap the underlying JPA collection in our manager object and return that.

Finally the test class:

```java
package au.id.lagod.dmexample.model;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.ContextConfiguration;

import au.id.lagod.dm.base.DomainObjectCollectionManager;
import au.id.lagod.dm.test.BaseChildObjectPersistenceTests;
import au.id.lagod.dmexample.model.customer.Customer;
import au.id.lagod.dmexample.model.group.Group;

@ContextConfiguration(classes = {au.id.lagod.dmexample.config.AppConfig.class})
public class GroupTest extends BaseChildObjectPersistenceTests<Group, Customer> {

    @Autowired
    protected ExampleModel model;
    
    @Override
    protected void doSetupBeforeTransaction() {
        model.getCustomers().create(getParentName());
        super.doSetupBeforeTransaction();
    }

    @Override
    protected void doTeardownAfterTransaction() {
        super.doTeardownAfterTransaction();
        removeParent();
    }

    @Override
    public Customer getParent() {
        return model.customers(getParentName());
    }

    @Override
    protected void removeParent() {
        model.getCustomers().remove(getParent());
        
    }

    @Override
    protected DomainObjectCollectionManager<Group> getChildObjectManager() {
        return getParent().getGroups();
    }

}
```

Because a Group can only exist in the context of a Customer, the test class has some setup and teardown to do.  Note also that we extend a different test class than before.  Knowing that this is a child object means we can require some extra methods and also generate one extra test, cascading delete from the parent.

Our model also has a Folder object, which we implement in exactly the same way as Group, which lets us move on to:

## Association objects

There's a many-to-many relationship between folders and groups.  We model that using an association object, GroupFolder, and a pair of one-to-many relationships, Group -> GroupFolder and Folder -> GroupFolder.

The entity itself is simple enough:

```java
package au.id.lagod.dmexample.model.group.folder;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.persistence.Table;

import au.id.lagod.dmexample.model.customer.folder.Folder;
import au.id.lagod.dmexample.model.group.Group;

@Entity
@Table(name="group_folders")
public class GroupFolder {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", updatable = false, nullable = false)   
                                                        protected Long id;
    
    @ManyToOne 
    @JoinColumn(name="group_id")                protected Group group;

    @ManyToOne 
    @JoinColumn(name="folder_id")               protected Folder folder; 

    protected GroupFolder() {}
    
    protected GroupFolder(Group group, Folder folder) {
        this.group = group;
        this.folder = folder;
    }
    
    public Group getGroup() { return group; }
    public Folder getFolder() { return folder; }
    
}
```

The managers have to take care of both ends of the association.  The algorithms are general, but as Java doesn't have real type parameters we have to implement them in the concrete managers.  

```java
package au.id.lagod.dmexample.model.group.folder;

import java.util.Collection;

import au.id.lagod.dm.base.AssociationCollectionManager;
import au.id.lagod.dmexample.model.customer.folder.Folder;
import au.id.lagod.dmexample.model.group.Group;

public class FolderGroupManager extends AssociationCollectionManager<Folder, GroupFolder, Group> {

    public FolderGroupManager(Folder parent, Collection<GroupFolder> c) {
        super(parent, c, "group",
                Group.class,
                GroupFolder.class);
    }

    @Override
    protected GroupFolder newAssociationObject(Group associate) {
        GroupFolder gf = new GroupFolder(associate, parent);
        parent.getGroupFolders().add(gf);
        associate.getGroupFolders().add(gf);
        return gf;
    }

    @Override
    protected void removeAssociationObject(GroupFolder ao) {
        parent.getGroupFolders().remove(ao);
        ao.getFolder().getGroupFolders().remove(ao);
    }

    @Override
    protected Group getAssociate(GroupFolder ao) {
        return ao.getGroup();
    }

}
```
The two managers are almost identical, just with the types flipped.  

```java
package au.id.lagod.dmexample.model.group.folder;

import java.util.Collection;

import au.id.lagod.dm.base.AssociationCollectionManager;
import au.id.lagod.dmexample.model.customer.folder.Folder;
import au.id.lagod.dmexample.model.group.Group;

public class GroupFolderManager extends AssociationCollectionManager<Group, GroupFolder, Folder> {

    public GroupFolderManager(Group parent, Collection<GroupFolder> c) {
        super(parent, c, "folder",
                Folder.class,
                GroupFolder.class);
    }

    @Override
    protected GroupFolder newAssociationObject(Folder associate) {
        GroupFolder gf = new GroupFolder(parent, associate);
        parent.getGroupFolders().add(gf);
        associate.getGroupFolders().add(gf);
        return gf;
    }

    @Override
    protected void removeAssociationObject(GroupFolder ao) {
        parent.getGroupFolders().remove(ao);
        ao.getFolder().getGroupFolders().remove(ao);
    }

    @Override
    protected Folder getAssociate(GroupFolder ao) {
        return ao.getFolder();
    }

}
```

And then add the collections and managers to the parent objects:

```java
public class Group extends BaseDomainObject implements ChildDomainObject {

    @OneToMany(mappedBy="group", cascade = CascadeType.ALL, orphanRemoval = true)
    protected Set<GroupFolder> folderSet = new HashSet<GroupFolder>();

    public GroupFolderManager getGroupFolders() {
        return new GroupFolderManager(this, folderSet);
    }

}
```

```java
public class Folder extends BaseDomainObject implements ChildDomainObject {

    @OneToMany(mappedBy="group", cascade = CascadeType.ALL, orphanRemoval = true)
    protected Set<GroupFolder> groupSet = new HashSet<GroupFolder>();

    public FolderGroupManager getGroupFolders() {
        return new FolderGroupManager(this, groupSet);
    }

}
```

Finally the test class.  The basic idea is that we have manage the two parents of the association, so that the tests can test creating and removing associations between them.  This works reasonably cleanly because in this case both parents have text keys.  If that's not true there's a bunch more logic you have to override and the benefit of the base test class is somewhat diluted.

```java
package au.id.lagod.dmexample.model;

import static org.junit.Assert.assertEquals;

import org.junit.Ignore;
import org.junit.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.ContextConfiguration;


import au.id.lagod.dm.base.DomainObjectCollectionManager;
import au.id.lagod.dm.test.AssociationPersistenceTests;
import au.id.lagod.dmexample.model.customer.folder.Folder;
import au.id.lagod.dmexample.model.group.Group;
import au.id.lagod.dmexample.model.group.folder.GroupFolder;
import au.id.lagod.dmexample.model.group.folder.GroupFolderManager;

@ContextConfiguration(classes = {au.id.lagod.dmexample.config.AppConfig.class})
public class GroupFolderTest extends AssociationPersistenceTests<GroupFolder, Group, Folder> {
    private static final String CUSTOMER_NAME = "GroupFolderTest";
    @Autowired
    protected ExampleModel model;
    
    @Override
    protected void doSetupBeforeTransaction(){
        model.getCustomers().create(CUSTOMER_NAME);
        getParent1Manager().create(parent1Name);
        getParent2Manager().create(parent2Name);
        getParent2Manager().create(parent2InTestName);
        super.doSetupBeforeTransaction();
    }
    
    @Override
    protected void doTeardownAfterTransaction(){
        super.doTeardownAfterTransaction();
        model.getCustomers().remove(model.customers(CUSTOMER_NAME));
    }


    @Override
    protected DomainObjectCollectionManager<Group> getParent1Manager() {
        return model.customers(CUSTOMER_NAME).getGroups();
    }

    @Override
    protected DomainObjectCollectionManager<Folder> getParent2Manager() {
        return model.customers(CUSTOMER_NAME).getFolders();
    }

    @Override
    protected GroupFolderManager getChildObjectManager() {
        return getParent1().getGroupFolders();
    }

    @Override
    public Group getParent1() {
        return getParent1Manager().get(parent1Name);
    }

    @Override
    protected Folder getParent2() {
        return getParent2Manager().get(parent2Name);
    }

    @Override
    protected Folder getParent2InTest() {
        return getParent2Manager().get(parent2InTestName);
    }

    @Override
    protected String getFindKey() {
        return "folder." + Folder.getTextKeyField(Folder.class);
    }

    @Override
    protected Object getFindValue() {
        return getParent2().getTextKey();
    }
    
    @Override
    @Test
    public void testGetAttached() {
        sf.getCurrentSession().update(domainObject);
        sf.getCurrentSession().update(((GroupFolder) domainObject).getFolder());
        
        GroupFolder domainObject2 = getChildObject();
        
        assertEquals(domainObject.getId(), domainObject2.getId());
        assertEquals(domainObject, domainObject2);

        checkCreatedObject(domainObject2);
    }





}
```

Note the teardown method just deletes the customer and relies on cascading to do the rest.

We have a go at testing detached and then re-attached objects.  This is a pretty dodgy thing to do in general.  It's nice if this test works, but feel free to ignore it if it's hard to implement.

### A note about association schemas

We have the luxury of designing the database schema for this example project, so we're going to do two things that simplify the inherent ugliness of association mappings:

- use a join table
- make sure the join table has its own primary key column

There are robust methods for dealing with schemas that don't have those, but they are verbose and don't really add anything conceptually.  They're workarounds for bad (from an ORM point of view) schemas, and they look like workarounds, so we've taken the coward's way out here.

### A note about package structure

The package structure is somewhat arbitrary, but here's the reasoning. 

I want to keep all the association classes (the association object and the two managers) together.  Between the three of them they are the definition of the association.  What I don't want to do is have one manager in the group package, the other in the folder package, and the association object somewhere else.

Given that, it doesn't much matter whether my group-folder package goes under group, under folder, or neither.  Sometimes it's clear that you'll manage the association mostly from one side (i.e. add groups to folders more often than you'll add folders to groups).  In this case I've chosen to favour the group side.

# Advanced topics

So far we have a root customer object, child collections, and associations.  You can build out an entire domain model just like this.  However, it's a pretty dumb model so far, with not much in the way of real domain logic, and we've really just stayed on the happy path.  Time to stray a little.

## Finders

Every collection manager has a CollectionFinder by default.  FinderReplacer is there to swap that out for a HibernateFinder instead.  Queries are treated like a dangerous but necessary exception for a few reasons. The main one is that dm has a strong collection paradigm with a lot of emphasis on how things are connected to each other, and direct queries are an instant breach of every encapsulation wall there is.  So there's a kind of graceful degradation path, starting with the collection finder, then the vanilla HibernateFinder which is just a drop-in replacement with the same interface, and then finally a custom HibernateFinder subclass where you can write your own queries.  

Even once you have a custom HibernateFinder, it should implement an interface for which there's a CollectionFinder implementation as well.  This is kind of double-work, but it has two benefits: one is the model still works when disconnected from the DB, which is great for unit tests; and the other is that if you're struggling to write a collection-based equivalent of your query, that's a good sign that you're crossing too many boundaries in your SQL.  

And then of course for the ultimate fallback, you can just ignore the unit test-ability, ignore the collection equivalent, and go for it.  I just wanted to make it feel like a hack because it *is* a hack.

The other thing is that jumping straight to SQL is everyone's go-to premature optimisation, where as in fact there are many situations where it's actually slower, and many more where the difference doesn't matter (and certainly isn't worth driving a truck through your model for).

## Validation

## Optimizations

As always, if you need to process large amounts of complex data then Hibernate isn't a good choice.  You may even need to write custom SQL for each use case.  However, for the "human scale" problems that dm is aimed at, querying isn't the main culprit for performance problems.  If you mark -to-one associations as lazy then most fetches will involve one table, and querying many thousands of records is relatively quick.  The main issue with collections that size is hydration (mapping the resultset rows into objects), and there are some simple things that make that faster.

Like all optimizations, all of these things make the code less clear and more bug-prone, so use them only when testing indicates that you need them.

### Use a full-service constructor

Create a constructor for the entity that includes every field.  Hibernate will use that constructor to populate the entity.  Without it, Hibernate will use reflection, which is significantly slower over hundreds of entities.

### Mark -to-one relationships as lazy

By default, many-to-one relationships are eagerly fetched.  Make them lazy to avoid unnecessary joins and reduce the number of entities being hydrated.

### But avoid repeated lazy loads

Relationships that you always (or usually) follow should not be marked lazy.  If you know you're going to load it anyway, an eager fetch is faster than a lazy fetch. A good example is the many-to-one relationship a child object has with the parent.

### Use read-only transactions

Read-only transactions are no faster, but they do use significantly less memory, so if you have a big enough result set that you're thinking about performance optimisation then throw this one in as well.

### Avoid very long lists of fields

Hydration overhead is per-field.  Splitting little-used fields out into a subsidiary object can have a benefit over dozens of fields and thousands of entities.  The greatest benefit, but also the greatest obfuscation of the model, comes from dividing your entity in a summary entity and a full entity, both mapped to the same table.  The complexity here comes from the fact that you have to manage keeping the two in sync and/or casting between them.  But even using an embedded object, although it doesn't affect fetch, does reduce hydration overhead.

### Cache XML to POJO conversions

Parsing XML fields into POJOs can have an impact over thousands of entities, so modify getters based on underlying xml fields to cache their results.  Don't forget to invalidate the cache!

### Switch to a hibernate finder

The default collection finder will load all the entities in the collection, and then filter.  The hibernate finder filters (adds  WHERE clause to the query), and then loads.  For a few dozen to a hundred entities the difference is negligible, not enough to justify the added code.  Above that, the difference is still negligible if you load most records anyway.  When you're loading a small subset of a large collection, the hibernate finder can make a big difference.

The standard hibernate finder follows the same search syntax as the collection finder, so it's a drop-in replacement.  You can extend it to add custom filtering logic or even handcrafted queries if needed.


## Non-cascaded relationships

## Three-way many-to-many relationships

## Objects without natural keys

