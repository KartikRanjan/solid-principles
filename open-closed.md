# Open-Closed Principle (OCP)

The Open-Closed Principle states that software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. This means you should be able to add new functionality without changing existing code.

## Violation Example

Modifying existing code to add new behavior, which can introduce bugs.

### JavaScript Violation

```javascript
class AreaCalculator {
  calculate(shape) {
    if (shape.type === 'circle') {
      return Math.PI * shape.radius ** 2;
    } else if (shape.type === 'square') {
      return shape.side ** 2;
    }
    // To add a new shape, modify this method
  }
}
```

### Java Violation

```java
public class AreaCalculator {
    public double calculate(Shape shape) {
        if (shape.getType().equals("circle")) {
            return Math.PI * shape.getRadius() * shape.getRadius();
        } else if (shape.getType().equals("square")) {
            return shape.getSide() * shape.getSide();
        }
        // To add a new shape, modify this method
        return 0;
    }
}

class Shape {
    private String type;
    private double radius;
    private double side;

    // Constructors, getters, setters
}
```

## Correct Implementation

Use abstraction and polymorphism to extend behavior without modifying existing code.

### JavaScript Example

```javascript
class Shape {
  area() {
    throw new Error('Area method should be implemented');
  }
}

class Circle extends Shape {
  constructor(radius) {
    super();
    this.radius = radius;
  }

  area() {
    return Math.PI * this.radius ** 2;
  }
}

class Square extends Shape {
  constructor(side) {
    super();
    this.side = side;
  }

  area() {
    return this.side ** 2;
  }
}

class AreaCalculator {
  calculate(shape) {
    return shape.area();
  }
}

// To add a new shape, create a new class extending Shape
```

### Java Example

```java
public abstract class Shape {
    public abstract double area();
}

public class Circle extends Shape {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
}

public class Square extends Shape {
    private double side;

    public Square(double side) {
        this.side = side;
    }

    @Override
    public double area() {
        return side * side;
    }
}

public class AreaCalculator {
    public double calculate(Shape shape) {
        return shape.area();
    }
}

// To add a new shape, create a new class extending Shape