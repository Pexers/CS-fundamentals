<h1 align='center'>Object-Oriented Programming</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Object-Oriented Programming (OOP) is a programming paradigm based on "objects", which hold data and the code that works on that data. OOP organizes software around objects rather than functions and logic. It makes code more modular and reusable.

## Core Concepts

The examples leave out the enclosing class and `main` method to keep them short, so they run as they are in JShell, Java's interactive shell.

### Object

An object is an instance of a class. It bundles data and behavior. Objects interact with one another and often model real-world entities.

```java
// Example: Creating an object
class Car {
	String model;
	void drive() {
		System.out.println("Driving " + model);
	}
}

Car myCar = new Car();
myCar.model = "Toyota";
myCar.drive();
```

### Class

A class is a blueprint for creating objects. It defines the attributes (data) and methods (behavior) that its objects will have.

```java
// Example: Defining a class
class Animal {
	String name;
	void speak() {
		System.out.println(name + " makes a sound.");
	}
}
```

### Inheritance

Inheritance lets a class (subclass) inherit fields and methods from another class (superclass). This allows code reuse and models "is-a" relationships.

```java
// Example: Inheritance
class Animal {
	void eat() {
		System.out.println("Animal eats.");
	}
}

class Dog extends Animal {
	void bark() {
		System.out.println("Dog barks.");
	}
}

Dog d = new Dog();
d.eat(); // Inherited method
d.bark(); // Dog's own method
```

### Polymorphism

Polymorphism lets code treat objects of different classes through a common superclass or interface. When a subclass overrides a method, the version that runs depends on the object's actual class at runtime, not on the variable's type. Method overloading (same name, different parameters) is the compile-time form of polymorphism.

```java
// Example: Polymorphism
class Animal {
	void speak() {
		System.out.println("Animal speaks.");
	}
}

class Cat extends Animal {
	@Override
	void speak() {
		System.out.println("Cat meows.");
	}
}

Animal a = new Cat();
a.speak(); // Output: Cat meows.
```

### Abstraction

Abstraction hides implementation details and exposes only what callers need. This reduces complexity.

```java
// Example: Abstraction using abstract class
abstract class Shape {
	abstract void draw();
}

class Circle extends Shape {
	@Override
	void draw() {
		System.out.println("Drawing a circle.");
	}
}

Shape s = new Circle();
s.draw();
```

### Encapsulation

Encapsulation restricts direct access to an object's data to protect its integrity. In Java, fields are usually made `private` and exposed through methods (getters and setters). Access modifiers (`private`, package-private, `protected`, `public`) control what is visible.

```java
// Example: Encapsulation
class Person {
	private String name;

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}
}

Person p = new Person();
p.setName("Alice");
System.out.println(p.getName());
```

### Interface

An interface defines a contract: a set of methods that implementing classes must provide. It usually doesn't say how to implement them (Java also allows `default` methods with a body). Unrelated classes can implement the same interface, which enables abstraction and polymorphism. A class can implement many interfaces but extend only one class.

```java
// Example: Interface
interface Drawable {
	void draw();
}

class Square implements Drawable {
	public void draw() {
		System.out.println("Drawing a square.");
	}
}

Drawable d = new Square();
d.draw();
```

## Terminology

- **subclass = derived class = child class:** A class that inherits from another class.
- **superclass = base class = parent class:** The class being inherited from.
- **concrete class:** A class you can instantiate (create objects from). It implements all its methods.
- **abstract class:** A class you can't instantiate. It may declare `abstract` methods that subclasses must implement.
