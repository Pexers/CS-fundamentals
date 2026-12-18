<h1 align='center'>Design Principles</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Design principles are guidelines, proposed by experienced software engineers, for writing clean code that is easy to maintain. Applying them consistently helps a project evolve without becoming harder to change.

## 1. SOLID

The SOLID principles aim to reduce dependencies, so engineers can change one part of the software without affecting others. They also make designs easier to understand, maintain and extend.

Robert C. Martin promoted these principles in the early 2000s, notably in his 2000 paper "_Design Principles and Design Patterns_". Michael Feathers later coined the SOLID acronym.

1. **Single Responsibility**. "_A class should have only one reason to change._" Each class or module should be responsible for a single part of the software's functionality. This also reduces merge conflicts: when each file has a single reason to change, different teams rarely edit the same file, and the conflicts that do happen are easier to resolve.
2. **Open-Closed**. Classes should be open for extension but closed for modification, a principle first stated by Bertrand Meyer in 1988. You should be able to add new functionality without changing existing code, because every change to tested, reliable code risks introducing bugs.
3. **Liskov Substitution**. Named after Barbara Liskov, who introduced it in 1987. Objects of a subclass must be usable wherever objects of its superclass are expected, without breaking the program. Think of the methods of the parent class as a contract: a subclass may extend this behavior, but never narrow it. A subclass that breaks the contract violates the LSP.
4. **Interface Segregation**. Many client-specific interfaces are better than one general-purpose interface. Clients should not be forced to depend on methods they don't use.
5. **Dependency Inversion**. High-level modules should not depend on low-level modules; both should depend on abstractions. In practice, classes should depend on interfaces or abstract classes instead of concrete classes. Code that consistently follows the Open-Closed Principle and the LSP usually follows the DIP too. [Dependency Injection](./Architectural%20%26%20Design%20Patterns.md#dependency-injection) is the most common way to apply it.

## 2. DRY - Don't Repeat Yourself

Popularized by the book "_The Pragmatic Programmer_" (1999), the DRY principle states that "_every piece of knowledge must have a single, unambiguous, authoritative representation within a system_."

DRY aims to reduce duplicated code, logic and data, which lowers technical debt and makes systems easier to maintain. Duplicated code makes bugs and inconsistencies more likely, and changes harder to manage.

**How to apply DRY:**
- Extract repeated code into functions, classes or modules.
- Use configuration files or constants for repeated values.
- Use existing frameworks and libraries instead of reinventing the wheel.
- Refactor similar logic into reusable components.

## 3. KISS - Keep It Simple, Stupid

The KISS principle is about striving for simplicity. Modern programming languages, frameworks and APIs offer powerful features for building sophisticated solutions, and developers may be tempted to write "clever" code that uses them all. KISS favors solutions with less inheritance, less polymorphism, fewer classes, etc.

A simple solution may look boring or even "stupid", but it's easy to understand, and that is worth more than being clever. This doesn't mean avoiding features like inheritance and polymorphism entirely. Use them only when they're needed or bring a clear advantage.

KISS is a very general principle, so how to apply it depends on the design problem. Some strategies:
- Prefer delegation and simple `if` statements over inheritance, polymorphism, dynamic binding and other complex OOP concepts when they aren't needed.
- Avoid low-level optimizations, such as Assembly, bit operations and pointers, when a slower implementation works just fine.
- Avoid unnecessary classes and methods, as well as large code blocks.
- Use private methods instead of a new class for small, loosely related pieces of functionality.

## 4. YAGNI - You Aren't Gonna Need It

The YAGNI principle states that features should only be added when they're actually needed. It stops developers from wasting effort on features they assume will be needed in the future.

Unlike KISS, which avoids unnecessary complexity, YAGNI avoids unnecessary functionality.

## 5. SoC - Separation of Concerns

Separation of Concerns (SoC) organizes a software system so that each part handles a distinct concern. A concern is any area of focus in a program, such as data storage, user interface, business logic or security.

Separating concerns makes the code easier to understand, maintain and extend. Changes in one part are less likely to affect others, which reduces bugs and makes collaboration easier. For example, in a web application, the code that handles HTTP requests should be separate from the code that accesses the database.

Common ways to apply SoC are layers (such as presentation, business and data layers), modules, or services that each handle one aspect of the application. See [Architectural Patterns](./Architectural%20%26%20Design%20Patterns.md#architectural-patterns).
