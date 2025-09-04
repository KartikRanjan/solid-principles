# SOLID Principles Overview

SOLID is an acronym for five design principles in object-oriented programming that aim to make software designs more understandable, flexible, and maintainable. These principles were introduced by Robert C. Martin.

## The Principles

### S - Single Responsibility Principle (SRP)
A class should have only one reason to change, meaning it should have only one job or responsibility.

### O - Open-Closed Principle (OCP)
Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification.

### L - Liskov Substitution Principle (LSP)
Subtypes must be substitutable for their base types without altering the correctness of the program.

### I - Interface Segregation Principle (ISP)
Clients should not be forced to depend on interfaces they do not use. Many client-specific interfaces are better than one general-purpose interface.

### D - Dependency Inversion Principle (DIP)
High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions.

For detailed explanations and examples in JavaScript and Java, refer to the individual principle files:
- [Single Responsibility Principle](./single-responsibility.md)
- [Open-Closed Principle](./open-closed.md)
- [Liskov Substitution Principle](./liskov-substitution.md)
- [Interface Segregation Principle](./interface-segregation.md)
- [Dependency Inversion Principle](./dependency-inversion.md)