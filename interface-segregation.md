# Interface Segregation Principle (ISP)

The Interface Segregation Principle states that no client should be forced to depend on methods it does not use. This is achieved by splitting large interfaces into smaller, more specific ones.

## Violation Example

A large interface that forces implementing classes to provide unnecessary methods.

### JavaScript Violation

In JavaScript, we simulate interfaces with classes or objects.

```javascript
class Printer {
  print() {
    throw new Error('print must be implemented');
  }

  fax() {
    throw new Error('fax must be implemented');
  }

  scan() {
    throw new Error('scan must be implemented');
  }
}

class BasicPrinter extends Printer {
  print() {
    console.log('Printing');
  }

  fax() {
    // Not needed, but forced to implement
    throw new Error('Fax not supported');
  }

  scan() {
    // Not needed, but forced to implement
    throw new Error('Scan not supported');
  }
}
```

### Java Violation

```java
public interface Printer {
    void print();
    void fax();
    void scan();
}

public class BasicPrinter implements Printer {
    @Override
    public void print() {
        System.out.println("Printing");
    }

    @Override
    public void fax() {
        // Not needed, but forced to implement
        throw new UnsupportedOperationException("Fax not supported");
    }

    @Override
    public void scan() {
        // Not needed, but forced to implement
        throw new UnsupportedOperationException("Scan not supported");
    }
}
```

## Correct Implementation

Split into smaller interfaces.

### JavaScript Example

```javascript
class Printable {
  print() {
    throw new Error('print must be implemented');
  }
}

class Faxable {
  fax() {
    throw new Error('fax must be implemented');
  }
}

class Scannable {
  scan() {
    throw new Error('scan must be implemented');
  }
}

class BasicPrinter extends Printable {
  print() {
    console.log('Printing');
  }
}

class MultiFunctionPrinter extends Printable {
  constructor() {
    super();
    this.faxable = new FaxableImpl();
    this.scannable = new ScannableImpl();
  }

  print() {
    console.log('Printing');
  }

  fax() {
    this.faxable.fax();
  }

  scan() {
    this.scannable.scan();
  }
}

class FaxableImpl extends Faxable {
  fax() {
    console.log('Faxing');
  }
}

class ScannableImpl extends Scannable {
  scan() {
    console.log('Scanning');
  }
}
```

### Java Example

```java
public interface Printable {
    void print();
}

public interface Faxable {
    void fax();
}

public interface Scannable {
    void scan();
}

public class BasicPrinter implements Printable {
    @Override
    public void print() {
        System.out.println("Printing");
    }
}

public class MultiFunctionPrinter implements Printable, Faxable, Scannable {
    @Override
    public void print() {
        System.out.println("Printing");
    }

    @Override
    public void fax() {
        System.out.println("Faxing");
    }

    @Override
    public void scan() {
        System.out.println("Scanning");
    }
}