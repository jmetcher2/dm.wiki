<!-- MarkdownTOC autolink="true" -->
<!-- /MarkdownTOC -->

# Create a new root entity

- Create the entity class
- Create the manager
- Add the manager as a field in the model object, with getter
- In the bootstrapper, inject a TableSet backing collection into the manager

```java
@Entity
@Table(name="customers")
public class Customer extends BaseDomainObject { ... }

public class CustomerManager extends DomainObjectCollectionManager<Customer> { ...}

public class ExampleModel extends au.id.lagod.dm.collections.Model {
    ...
    private CustomerManager customers = new CustomerManager();
    public CustomerManager getCustomers() { return customers;  }
}

public class InMemoryBootstrapper extends Bootstrapper {
    ...
    protected void doBootstrap(Model model) {
        ...
        dmModel.getCustomers().setCollection(new TableSet<Customer>(sf, Customer.class));
    }

}
```
