# 8.1 Dependency Injection

## What is DI? (page 1-3) 

- An object-oriented design principle
- Gives **loosely coupled** code (classes don't depend tightly on each other)
- Makes implementations easy to change
- Focuses on composing objects and their dependencies

**Rule:**
- A class doesn't create its dependencies itself.
- No `new` for dependencies inside the class
- It receives them through the **constructor** or a **setter**, which is the "injection"
- All object creation ends up in one place
![[8/dependency_injection_before_after.svg|573]]
**Also called Inversion of Control (IoC):**
- Normally, an object creates its own dependencies
- With DI, control is inverted: other code creates them and hands them in
- This lets a class **substitute one object for another**

---
## Example: ATM Without DI (page 4-11)

Source: [https://github.com/ladyusa/atm](https://github.com/ladyusa/atm)

**UML:**
![[8/atm_uml_class_diagram.png]]
**Dependency chain:** 
- `AtmUI → ATM → Bank → DataSourceDB`
- `Bank → Customer → BankAccount`

### `BankAccount` & `DataSourceDB` 

```java
public class BankAccount {
    private int id;
    private String name;
    private double balance;
    // ... code ...
}

public class DataSourceDB {
    public Map<Integer, Customer> readCustomers() {
        // ... code ...
    }
}
```

- Both are at the bottom of the chain
- Neither creates any other object, so they have no dependency problem
- `readCustomers()` returns a map of customer id to `Customer`

### `Customer` 

```java
public class Customer {
    private int id;
    private String name;
    private int pin;
    private BankAccount account;

    public Customer(int id, String name, int pin, double balance) {
        this.id = id;
        this.name = name;
        this.pin = pin;
        this.account = new BankAccount(id, name, balance);   // creates its own account
    }
    // ... code ...
}
```

- The constructor takes `balance` only so it can pass it on to a new `BankAccount`
- `Customer` creates its own `BankAccount` with `new`
- This one is fine. It is a data class, and a customer always owns its account (slide 12 explains why)

### `Bank`

```java
public class Bank {
    private String name;
    private Map<Integer, Customer> customers;
    private DataSourceDB dataSource;

    public Bank(String name) {
        this.name = name;
        this.dataSource = new DataSourceDB();                 // creates its own data source
        this.customers = dataSource.readCustomers();          // uses it right away
    }
    // ... code ...
}
```

- `Bank` creates a `DataSourceDB` and immediately uses it to load all customers
- `Bank` is locked to the database. To read from a file, you must edit `Bank`
- This is the main problem case in the lecture

### `ATM`

```java
public class ATM {
    private Bank bank;
    private Customer loginCustomer;

    public ATM() {
        this.bank = new Bank();          // creates its own Bank
        this.loginCustomer = null;       // nobody logged in yet
    }
    // ... code ...
}
```

- `ATM` can only ever use the `Bank` it builds itself
- `loginCustomer` is `null` until someone logs in via `validateCustomer()`
- The slide writes `new Bank()` with no arguments, but `Bank`'s constructor needs a `name`. This is an inconsistency in the slide

### `AtmUI`

```java
public class AtmUI {
    private ATM atm;

    public AtmUI() {
        this.atm = new ATM();            // creates its own ATM
    }
    // ... code ...
}
```

- Same pattern again, one level up the chain

### `Main`

```java
public class Main {
    public static void main(String[] args) {
        AtmUI atmUI = new AtmUI();
        atmUI.run();
    }
}
```

- `Main` looks very clean, but this is misleading
- One `new AtmUI()` secretly triggers a chain: `AtmUI` creates `ATM`, which creates `Bank`, which creates `DataSourceDB`
- You can't see or control any of that from `Main`

**Problems:**
- Every class hard-wires its dependency: `ATM` can only use its own `Bank`, and `Bank` can only use `DataSourceDB`
- `new` calls are scattered across four classes (`Bank`, `ATM`, `AtmUI`, plus `Customer`)
- To change anything, you must edit the class that contains the `new`
- You can't test `ATM` with a fake `Bank`, because it always builds the real one

---
## What Should Be Injected? (page 12-13)

Inject only when the dependency **may differ between runs**.

- `ATM` can use a different `Bank`, so inject
- `Customer` always has its own `BankAccount`, so don't inject

| Class type        | Examples                            | Lifetime                             | DI? |
| ----------------- | ----------------------------------- | ------------------------------------ | --- |
| **Data class**    | `Customer`, `BankAccount`           | Created when needed                  | No  |
| **Service class** | database, controller, `Bank`, `ATM` | Persistent (start to end of program) | Yes |

- **DB access** — swap DB / file / fake without editing callers  
- **`Bank`** — inject the data source so bank logic stays testable/swappable  
- **`ATM`** — inject `Bank` so ATM flows aren’t glued to one bank  
- **Controllers** — inject services so the entry point isn’t hard-wired  

## ATM With DI (page 14-18)

Source: https://github.com/ladyusa/atm-di

**Idea:** every class stops calling `new` for its dependency and receives it as a constructor parameter instead.

**Unchanged classes:** `BankAccount`, `DataSourceDB` and `Customer` are not shown again.

- `BankAccount` and `DataSourceDB` have no dependencies.
- `Customer` still does `new BankAccount(...)`, because it is a data class and doesn't need DI (slide 12).

###  `Bank`

```java
public class Bank {
    private String name;
    private Map<Integer, Customer> customers;
    private DataSourceDB dataSource;

    public Bank(String name, DataSourceDB dataSource) {
        this.name = name;
        this.dataSource = dataSource;                    // received, not created
        this.customers = dataSource.readCustomers();
    }
    // ... code ...
}
```

```diff
- public Bank(String name) {
+ public Bank(String name, DataSourceDB dataSource) {
      this.name = name;
-     this.dataSource = new DataSourceDB();
+     this.dataSource = dataSource;
      this.customers = dataSource.readCustomers();
  }
```

- `Bank` no longer creates the data source. It gets one from outside.
- The rest of the constructor is the same: it still loads the customers right away.
- `Bank` still names the concrete type `DataSourceDB`, so it is not fully flexible yet. The interface in slides 19-24 fixes this.

### `ATM`

```java
public class ATM {
    private Bank bank;
    private Customer loginCustomer;

    public ATM(Bank bank) {
        this.bank = bank;                // received, not created
        this.loginCustomer = null;
    }
    // ... code ...
}
```

```diff
- public ATM() {
-     this.bank = new Bank();
+ public ATM(Bank bank) {
+     this.bank = bank;
      this.loginCustomer = null;
  }
```

- `ATM` can now work with any `Bank` object it is given.
- `loginCustomer` is still `null` at the start, since nobody has logged in yet.
- This also removes the slide 9 inconsistency, where `new Bank()` was missing the `name` argument.

### `AtmUI`

```java
public class AtmUI {
    private ATM atm;

    public AtmUI(ATM atm) {
        this.atm = atm;                  // received, not created
    }
    // ... code ...
}
```

```diff
- public AtmUI() {
-     this.atm = new ATM();
+ public AtmUI(ATM atm) {
+     this.atm = atm;
  }
```

- Same pattern one level up. `AtmUI` just uses the `ATM` it receives.

### `Main`

```java
public class Main {
    public static void main(String[] args) {
        DataSourceDB dataSource = new DataSourceDB();
        Bank bank = new Bank("My Bank", dataSource);
        ATM atm = new ATM(bank);
        AtmUI atmUI = new AtmUI(atm);
        atmUI.run();
    }
}
```

```diff
  public static void main(String[] args) {
-     AtmUI atmUI = new AtmUI();
+     DataSourceDB dataSource = new DataSourceDB();
+     Bank bank = new Bank("My Bank", dataSource);
+     ATM atm = new ATM(bank);
+     AtmUI atmUI = new AtmUI(atm);
      atmUI.run();
  }
```

Walking through it line by line:

1. `new DataSourceDB()` creates the bottom of the chain first, since it depends on nothing.
2. `new Bank("My Bank", dataSource)` creates `Bank` and injects the data source.
3. `new ATM(bank)` creates `ATM` and injects the bank.
4. `new AtmUI(atm)` creates `AtmUI` and injects the ATM.
5. `atmUI.run()` starts the program.

- Objects are built **bottom-up**, and each finished object is passed into the next one.
- `Main` is now the **only place** where service objects are created and wired together.
- The hidden chain from slide 11 is now visible and controllable.

| **Before vs after:**                   | Without DI             | With DI               |
| -------------------------------------- | ---------------------- | --------------------- |
| Who creates `DataSourceDB`?            | `Bank`                 | `Main`                |
| Who creates `Bank`?                    | `ATM`                  | `Main`                |
| Who creates `ATM`?                     | `AtmUI`                | `Main`                |
| `new` calls for services               | scattered in 3 classes | all in `Main`         |
| Constructors                           | no parameters          | take their dependency |
| Can use a different `Bank` with `ATM`? | No                     | Yes                   |

--- 
## What DI fixed and what it didn't

**Fixed:**
- Each class can receive a different object in a different run
- Object creation is in one place
- You can pass in a test object instead of the real one

**Still a problem:**
- `Bank` still depends on the concrete class `DataSourceDB`
- Switching to a file means editing both `Bank` and `Main` (slide 20)
- The layer of indirection (interface) in slides 21-24 solves this

## The Limit of Plain DI (page 19-20)

Switching from database to file still forces edits in **two** classes:

```diff
 // Bank (a domain class, should be stable)
- private DataSourceDB dataSource;
+ private DataSourceFile dataSource;
- public Bank(String name, DataSourceDB dataSource)
+ public Bank(String name, DataSourceFile dataSource)

 // Main
- DataSourceDB dataSource = new DataSourceDB();
+ DataSourceFile dataSource = new DataSourceFile("customers.txt");
```

`Bank` is still tied to one **concrete** class.

--- 
## Layer of Indirection (page 21-25)

**Idea:** insert an **interface** between classes.

- Makes implementations easier to change
- Gives a **testable design** (e.g. a fake `DataSource` with made-up customers)

**Diagram:**
![[8/bank_datasource_db_direct_dependency.png|189]]![[8/bank_datasource_interface_indirection.png|497]]

**Code:**

```java
public interface DataSource {
    Map<Integer, Customer> readCustomers();
}
public class DataSourceDB   implements DataSource { ... }
public class DataSourceFile implements DataSource { ... }
```

```diff
 // Bank
- private DataSourceDB dataSource;
+ private DataSource dataSource;
- public Bank(String name, DataSourceDB dataSource)
+ public Bank(String name, DataSource dataSource)
```

**Switching to a file:** only `Main` changes.

```java
DataSourceFile dataSourceFile = new DataSourceFile("customers.txt");
Bank bank = new Bank("My Bank", dataSourceFile);
```

**Benefits:**
- Very easy to change implementation
- No changes to domain classes, only `main`, which is already unstable
- Flexible design

## Summary (page 26)

|Stage|Class...|You can swap...|
|---|---|---|
|**No DI**|creates its dependencies|nothing|
|**DI**|receives dependencies via constructor/setter|the **object**|
|**DI + interface**|receives anything implementing the interface|the **implementation**, without editing the class|

---
# 8.2 Spring Framework?

**Framework:**
- A library of classes you build your application on
- It helps with:
    - **database** connectivity
    - **transaction** management
    - **fault** tolerance
    - **modular** systems
- It promotes **flexibility, extensibility, and reusability**

## Framework Modules

The diagram below groups Spring into layers:

![[8/spring_framework_modules.png|453]]

### Core Container
The Core Container is the foundation that everything else sits on.

| Module             | Role                                                          |
| ------------------ | ------------------------------------------------------------- |
| **spring-core**    | Utilities for other modules, manages bean life cycle          |
| **spring-beans**   | Does DI and IoC, removes the need for hand-written singletons |
| **spring-context** | Resource loading, internationalization (`ApplicationContext`) |
| **SpEL**           | Spring Expression Language                                    |

**Bean:** an object Spring creates and manages (a POJO is one you create with `new`).

**SpEL:** a mini language evaluated at runtime, written as `#{...}`, used to read properties or compute values, e.g. `@Value("#{2 * 10}")`. It isn't needed for the ATM examples.

### Web and Data Access

- **Web:** includes Web, Web-MVC, Web-Socket, and Web-Portlet (modules `spring-web`, `spring-mvc`)
- **Data Access / Integration:** 
	- talks to databases and external interfaces. 
	- It includes JDBC, ORM, JPA, and Transaction (modules `spring-jdbc`, `spring-jpa`).
	
### ORM and AOP

- **Object-Relational Mapping (ORM):** integrates with ORM APIs such as **Hibernate**, so you work with objects instead of raw SQL tables
- **Aspect-Oriented Programming (AOP):** supports aspect-oriented programming, which is about **separation of responsibility** (keeping cross-cutting concerns out of the main logic)

---
## Spring Projects (Slides 7-8)

Spring has many projects for different needs, including deployment, cloud, big data, and security.

|Project|Purpose|
|---|---|
|**Spring Framework**|IoC, dependency injection, DAO, JDBC, ORM, etc.|
|**Spring Boot**|Creates standalone, production-grade Spring apps that you can just run|
|**Spring Data**|Easy access to SQL and NoSQL data stores, plus map-reduce and cloud data services|
|**Spring Session**|API for managing a user's web session information|
|Spring Cloud, Spring Security, etc.|More at https://spring.io/projects/|

**Spring Boot features:**
- Embeds **Tomcat**, so there is no separate server to set up
- Simplifies Maven with **starter POMs**
- Supports application monitoring

**Link to the DI lecture:**
- In the DI lecture, `Main` created and wired the objects by hand
- In Spring, the **Core Container** (`spring-beans`) does that job: it creates the beans and injects dependencies for you
- So Spring is **DI done automatically by the framework**.

---

# 8.3 Spring IoC

### Two type of classes in software using Spring
![[8/pojo_vs_bean_spring.svg|529]]
- **POJO** (Plain Old Java Object): a normal Java class, created with `new`
- **Bean**: an object that **Spring creates** for you

### Spring's goals

- **Reduce** **dependencies** among objects
- Promote using **interfaces** rather than implementations
- Use IoC / dependency injection
- **Lightweight:** most classes stay independent of Spring
    - Domain classes are still **POJOs**
    - Only classes that manage or service other classes need to know about Spring
![[8/domain_pojo_vs_service_spring_awareness.svg|637]]
### Spring Inversion of Control (IoC)

Spring IoC does the dependency injection for us. The **container** acts as an object manager:
![[8/spring_ioc_container_three_jobs.svg|658]]
- Creates objects (beans) from your specification, with no `new` needed
- Composes them (injects dependencies)
- Gives you an interface to get these objects

**Benefits:**

- Separates object creation from object execution
- Reduces dependency between components
- Makes implementation easy to change
- Makes software flexible, extensible and reusable

### Two types of classes (repeat from DI lecture)

|          | Data class                | Service class                                               |
| -------- | ------------------------- | ----------------------------------------------------------- |
| Examples | `Customer`, `BankAccount` | database read/write, controller                             |
| Lifetime | Created when used         | "Persistent": created at program start, lives until the end |
| DI?      | No                        | **Yes**, so these become beans                              |

### How Spring creates objects

Through configuration, in two styles:

- **Code-based**
- **Annotation-based**

### Setup

Starter code: https://github.com/ladyusa/atm-di-spring-starter

Add the Spring dependency in `pom.xml`:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>7.0.0-M9</version>
    </dependency>
</dependencies>
```

`spring-context` brings in the core container (beans, core, context) from the previous lecture.

## ATM with Spring: code-based (Slides 9-11)

### `AppConfig`

```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new DataSourceDB();
    }

    @Bean
    public Bank bank(DataSource dataSource) {
        return new Bank(dataSource);
    }

    @Bean
    public ATM atm(Bank bank) {
        return new ATM(bank);
    }

    @Bean
    public AtmUI atmUI(ATM atm) {
        return new AtmUI(atm);
    }
}
```

- `@Configuration`: marks this class as Spring configuration
- `@Bean`: placed on a method that returns an object we want Spring to manage
- The method **parameters are the dependencies**. For `atm(Bank bank)`, Spring finds the `Bank` bean and passes it in.
- This is the old `Main` from the DI lecture, moved into a config class

> [!TIP] Note
> use `@Bean` on methods that return the objects we want to use. This separates object creation from object execution.

**Compare with the DI lecture's `Main`:**

|DI `Main`|`AppConfig`|
|---|---|
|`new DataSourceDB()`|`dataSource()` bean|
|`new Bank(...)`|`bank(...)` bean|
|`new ATM(bank)`|`atm(bank)` bean|
|`new AtmUI(atm)`|`atmUI(atm)` bean|

- Notice the `dataSource()` bean returns the interface type `DataSource`. To switch to a file, you only change this one method.
- The slide writes `new Bank(dataSource)`, but earlier `Bank` took `(name, dataSource)`. The slide is inconsistent here.

### `Main`

```java
package atm;

import org.springframework.context.ApplicationContext;
import org.springframework.context.AnnotationConfigApplicationContext;

public class Main {
    public static void main(String[] args) {
    
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);
        // starts the Spring container and tells it to use `AppConfig` as its instructions.
            
        AtmUI atmUI = context.getBean(AtmUI.class);
        atmUI.run();
    }
}
```

```diff
- DataSourceDB dataSource = new DataSourceDB();
- Bank bank = new Bank("My Bank", dataSource);
- ATM atm = new ATM(bank);
- AtmUI atmUI = new AtmUI(atm);
+ ApplicationContext context =
+     new AnnotationConfigApplicationContext(AppConfig.class);
+ AtmUI atmUI = context.getBean(AtmUI.class);
  atmUI.run();
```

- `AnnotationConfigApplicationContext(AppConfig.class)`: starts the Spring container, reads `AppConfig`, and builds all beans
- `context.getBean(AtmUI.class)`: asks the container for the `AtmUI` bean, **instead of using `new`**
- `atmUI.run()` is unchanged

> [!NOTE] Note
> only `Main` changes. All other classes are the same as in the DI version.

---
## ATM with Spring: annotation-based (Slides 12-20)

### Unchanged classes

```java
public class BankAccount { ... }   // simple data class
public class Customer { ... }      // simple data class
public interface DataSource { Map<Integer, Customer> readCustomers(); }
```

- Data classes and the interface don't change
- This matches slide 3: domain classes stay POJOs

### ⚙️ Step 1, let Spring create the objects

```java
@Component
public class DataSourceDB implements DataSource { ... }

@Component
public class Bank { ... }

@Component
public class ATM { ... }

@Component
public class AtmUI { ... }
```

- `@Component` tells Spring "create an object of this class for me"
- Only the **service classes** get it (not `Customer` or `BankAccount`)

### ⚙️ Step 2, let Spring inject dependencies

This is called **constructor injection**. `@Autowired` tells Spring what each class **needs**, and Spring figures out which bean to pass in.

```java
@Component
public class Bank {
    @Autowired
    public Bank(String name, DataSource dataSource) { ... }
}

@Component
public class ATM {
    @Autowired
    public ATM(Bank bank) { ... }
}

@Component
public class AtmUI {
    @Autowired
    public AtmUI(ATM atm) { ... }
}
```

- `@Autowired` on a constructor tells Spring to pass the dependent objects in through the parameters
- Spring matches parameters **by type**. `ATM(Bank bank)` gets the `Bank` bean.
- `Bank(DataSource)` gets `DataSourceDB`, because `DataSourceDB` implements `DataSource`
- The slide keeps `String name` in `Bank`'s constructor. Spring has no `String` bean to inject there, so this would fail as written. Treat it as a leftover from the old code.

### ⚙️ Step 3, `AppConfig` with `@ComponentScan`

```java
package atm;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan(basePackages = "atm")
public class AppConfig {
}
```

- The class body is **empty**, with no `@Bean` methods
- `@ComponentScan(basePackages = "atm")` tells Spring to search the `atm` package for `@Component` classes and create beans from them

### ⚙️ Step 4, `Main`

Same `Main` as the code-based version. Nothing changes.

### ⚠️ Field injection (not recommended)

`@Autowired` can go directly on a field, so no constructor is needed:

```java
@Component
public class ATM {
    @Autowired
    private Bank bank;
    // no constructor needed
}

@Component
public class AtmUI {
    @Autowired
    private ATM atm;
    // no constructor needed
}
```

```diff
  @Component
  public class ATM {
-     @Autowired
-     public ATM(Bank bank) { this.bank = bank; }
+     @Autowired
      private Bank bank;
  }
```

- This is called **field injection**
- It is **not recommended**. Use **constructor injection**.

### Which style to use?

Usually **mix both**:

|Style|Use for|
|---|---|
|**Code-based** (`@Bean`)|Objects from **library classes** (you can't add `@Component` to code you don't own)|
|**Annotation-based** (`@Component`)|Classes **you wrote yourself**|

## Clean Architecture in Spring Boot (Slide 21)

![[8/onion_architecture_layers.png|486]]

|Layer|Role|
|---|---|
|**Controllers / Request-Handling** (outer)|Receives external requests|
|**Services / Business Logic** (middle)|The application's rules|
|**Repositories / Data Access** (center)|Talks to the database|

- External requests enter from the outside and move inward through the layers
- In Spring Boot, each layer is made of beans that the container wires together with DI

## Annotation summary

|Annotation|Goes on|Meaning|
|---|---|---|
|`@Configuration`|config class|This class holds Spring configuration|
|`@Bean`|method in config class|Returned object is a bean (code-based)|
|`@Component`|your own class|Spring creates a bean from this class|
|`@Autowired`|constructor (or field)|Spring injects the dependencies|
|`@ComponentScan`|config class|Where to search for `@Component` classes|

## Progression across the lectures

1. **No DI:** classes create their own dependencies
2. **DI:** `Main` creates and wires everything by hand
3. **Spring IoC:** the container creates and wires everything from configuration, and `Main` only asks for the top-level bean

---

