<h1 align='center'>Architectural & Design Patterns</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

Patterns are proven, reusable solutions to problems that occur over and over again in software design. **Architectural patterns** define the high-level structure of an entire application or system, while **design patterns** solve smaller, recurring problems at the level of classes and objects. Both build on top of the [Design Principles](./Design%20Principles.md).

## Architectural Patterns

### Presentation patterns

These patterns separate the user interface from the business logic, following the Separation of Concerns principle:
- **MVC** (Model-View-Controller): the _Model_ holds the data and business logic, the _View_ renders it, and the _Controller_ handles user input and updates the Model. Widely used by web frameworks such as Spring MVC, Ruby on Rails and Django.
- **MVP** (Model-View-Presenter): similar to MVC, but the View is passive and all presentation logic lives in the _Presenter_, which makes it easier to unit test.
- **MVVM** (Model-View-ViewModel): the _ViewModel_ exposes data and commands that the View binds to, so the View updates automatically when the data changes. Common in Android, WPF and modern frontend frameworks.
- **VIPER** (View-Interactor-Presenter-Entity-Router): splits each screen into five components with a single responsibility each. Mostly used in iOS applications.

### System patterns

- **Layered (N-tier)**: the application is split into layers, each depending only on the one below it. The classic three-tier architecture has a _presentation_ tier, a _business logic_ tier and a _data_ tier.
- **Monolith**: the entire application is built and deployed as a single unit. Simple to develop, test and deploy at first, but harder to scale and evolve as it grows.
- **Microservices**: the application is split into small, independent services, each owning its data and deployed separately, often in [containers](../Infrastructure/Containerization/Container%20Engines.md). They can scale independently, but add the complexity of a [distributed system](../Infrastructure/Distributed%20Systems/Consistency%20%26%20Availability.md).
- **Event-driven**: components communicate by producing and consuming events, usually through a [message broker](../Infrastructure/Distributed%20Systems/Message%20Brokers.md), which decouples producers from consumers.

### Dependency Injection

Dependency Injection (DI) is a technique where an object receives the objects it depends on from the outside, instead of creating them itself. It's the most common way to apply the [Dependency Inversion](./Design%20Principles.md#1-solid) principle, and frameworks such as Spring are built around it.

```java
// Without DI: the class is tightly coupled to a concrete implementation
class OrderService {
	private final EmailSender sender = new SmtpEmailSender();
}

// With DI: the dependency is injected through the constructor
class OrderService {
	private final EmailSender sender;

	OrderService(EmailSender sender) {
		this.sender = sender;
	}
}
```

## Design Patterns

Popularized by the "_Design Patterns: Elements of Reusable Object-Oriented Software_" book by the _Gang of Four_, there are three types of design patterns:

- **Creational Patterns**: These patterns provide freedom of choice between creating objects by hiding the logic. The objects constructed are decoupled from the implemented system. Some of the examples of creational patterns are: Factory, Abstract Factory, Builder, Prototype and Singleton.
- **Structural Patterns**: These patterns help in defining how the structures of classes and objects should be like for defining the composition between classes, interfaces and objects. Some of the examples of structural patterns are: Adapter, Facade, Decorator and Proxy.
- **Behavioral Patterns**: These patterns help to define how the objects should communicate and interact with one another. Some of the examples of behavioral patterns are: Command, Iterator, Observer and Strategy.

| Pattern   | Type        | Problem it solves                                                                       |
| --------- | ----------- | --------------------------------------------------------------------------------------- |
| Singleton | Creational  | Ensures a class has only one instance, such as a shared configuration or connection pool. |
| Factory   | Creational  | Creates objects without exposing which concrete class is instantiated.                  |
| Builder   | Creational  | Builds complex objects step by step, avoiding constructors with many parameters.        |
| Adapter   | Structural  | Lets classes with incompatible interfaces work together.                                |
| Decorator | Structural  | Adds behavior to an object dynamically, without changing its class.                     |
| Facade    | Structural  | Provides a simple interface to a complex subsystem.                                     |
| Observer  | Behavioral  | Notifies multiple objects automatically when the state of another object changes.       |
| Strategy  | Behavioral  | Makes a family of algorithms interchangeable at runtime.                                |
