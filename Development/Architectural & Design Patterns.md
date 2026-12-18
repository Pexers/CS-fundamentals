<h1 align='center'>Architectural & Design Patterns</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

Patterns are proven, reusable solutions to problems that occur over and over again in software design. **Architectural patterns** define the high-level structure of an entire application or system, while **design patterns** solve smaller, recurring problems at the level of classes and objects. Both build on top of the [Design Principles](./Design%20Principles.md).

## Architectural Patterns

### Presentation patterns

These patterns separate the user interface from the business logic, following the Separation of Concerns principle:
- **MVC** (Model-View-Controller): the _Model_ holds the data and business logic, the _View_ renders it, and the _Controller_ handles user input and updates the Model. Widely used by web frameworks such as Spring MVC, Ruby on Rails and Django (which calls its variant MTV: Model-Template-View).
- **MVP** (Model-View-Presenter): similar to MVC, but the View is passive and all presentation logic lives in the _Presenter_, which makes it easier to unit test.
- **MVVM** (Model-View-ViewModel): the _ViewModel_ exposes data and commands that the View binds to, so the View updates automatically when the data changes. Common in Android, WPF and modern frontend frameworks.
- **VIPER** (View-Interactor-Presenter-Entity-Router): splits each screen into five components with a single responsibility each. Mostly used in iOS applications.

### System patterns

- **Layered (N-tier)**: the application is split into layers, each depending only on the one below it. The classic three-tier architecture has a _presentation_ tier, a _business logic_ tier and a _data_ tier.
- **Monolith**: the entire application is built and deployed as a single unit. Simple to develop, test and deploy at first, but harder to scale and evolve as it grows.
- **Microservices**: the application is split into small, independent services, each owning its data and deployed separately, often in [containers](../Infrastructure/Containerization/Container%20Engines.md). They can scale independently, but add the complexity of a [distributed system](../Infrastructure/Distributed%20Systems/Consistency%20%26%20Availability.md).
- **Event-driven**: components communicate by producing and consuming events, usually through a [message broker](../Infrastructure/Distributed%20Systems/Message%20Brokers.md), which decouples producers from consumers.

## Design Patterns

### Gang of Four Patterns

Popularized by the book "_Design Patterns: Elements of Reusable Object-Oriented Software_" (1994) by the _Gang of Four_ (Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides), design patterns are divided into three types:

- **Creational Patterns**: deal with object creation. They hide the creation logic, so the code is decoupled from the concrete classes it instantiates. Examples: Factory Method, Abstract Factory, Builder, Prototype and Singleton.
- **Structural Patterns**: define how classes and objects are composed into larger structures. Examples: Adapter, Facade, Decorator and Proxy.
- **Behavioral Patterns**: define how objects communicate and share responsibilities. Examples: Command, Iterator, Observer and Strategy.

| Pattern        | Type        | Problem it solves                                                                         |
| -------------- | ----------- | ----------------------------------------------------------------------------------------- |
| Singleton      | Creational  | Ensures a class has only one instance, such as a shared configuration or connection pool. |
| Factory Method | Creational  | Creates objects without exposing which concrete class is instantiated.                    |
| Builder        | Creational  | Builds complex objects step by step, avoiding constructors with many parameters.          |
| Adapter        | Structural  | Lets classes with incompatible interfaces work together.                                  |
| Decorator      | Structural  | Adds behavior to an object dynamically, without changing its class.                       |
| Facade         | Structural  | Provides a simple interface to a complex subsystem.                                       |
| Observer       | Behavioral  | Notifies multiple objects automatically when the state of another object changes.         |
| Strategy       | Behavioral  | Makes a family of algorithms interchangeable at runtime.                                  |

### Dependency Injection

Dependency Injection (DI) is a technique where an object receives the objects it depends on from the outside, instead of creating them itself. It's the most common way to apply the [Dependency Inversion](./Design%20Principles.md#1-solid) principle, and frameworks such as Spring are built around it.

```java
// Without DI: the class is tightly coupled to a concrete implementation
class OrderService {
	private final EmailSender sender = new SmtpEmailSender();
}
```

```java
// With DI: the dependency is injected through the constructor
class OrderService {
	private final EmailSender sender;

	OrderService(EmailSender sender) {
		this.sender = sender;
	}
}
```
