# Liskov Substitution Principle (LSP)

The Liskov Substitution Principle states that subtypes must be substitutable for their base types without altering the correctness of the program. In other words, if a program is using a base class, it should be able to substitute a derived class without affecting the functionality.

## Violation Example

A subclass that changes the behavior in a way that breaks the expectations of the base class.

### JavaScript Violation

```javascript
class Bird {
  fly() {
    console.log('Flying');
  }
}

class Ostrich extends Bird {
  fly() {
    throw new Error('Ostriches cannot fly');
  }
}

function makeBirdFly(bird) {
  bird.fly();
}

const sparrow = new Bird();
makeBirdFly(sparrow); // Works

const ostrich = new Ostrich();
makeBirdFly(ostrich); // Throws error, violation
```

### Java Violation

```java
public class Bird {
    public void fly() {
        System.out.println("Flying");
    }
}

public class Ostrich extends Bird {
    @Override
    public void fly() {
        throw new RuntimeException("Ostriches cannot fly");
    }
}

public class BirdDemo {
    public static void makeBirdFly(Bird bird) {
        bird.fly();
    }

    public static void main(String[] args) {
        Bird sparrow = new Bird();
        makeBirdFly(sparrow); // Works

        Bird ostrich = new Ostrich();
        makeBirdFly(ostrich); // Throws exception, violation
    }
}
```

## Correct Implementation

Design subclasses that adhere to the base class contract. For birds that can't fly, perhaps separate flying behavior.

### JavaScript Example

```javascript
class Bird {
  move() {
    console.log('Moving');
  }
}

class FlyingBird extends Bird {
  move() {
    console.log('Flying');
  }
}

class Ostrich extends Bird {
  move() {
    console.log('Running');
  }
}

function makeBirdMove(bird) {
  bird.move();
}

const sparrow = new FlyingBird();
makeBirdMove(sparrow); // Flying

const ostrich = new Ostrich();
makeBirdMove(ostrich); // Running
```

### Java Example

```java
public abstract class Bird {
    public abstract void move();
}

public class FlyingBird extends Bird {
    @Override
    public void move() {
        System.out.println("Flying");
    }
}

public class Ostrich extends Bird {
    @Override
    public void move() {
        System.out.println("Running");
    }
}

public class BirdDemo {
    public static void makeBirdMove(Bird bird) {
        bird.move();
    }

    public static void main(String[] args) {
        Bird sparrow = new FlyingBird();
        makeBirdMove(sparrow); // Flying

        Bird ostrich = new Ostrich();
        makeBirdMove(ostrich); // Running
    }
}