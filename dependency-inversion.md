# Dependency Inversion Principle (DIP)

The Dependency Inversion Principle states that high-level modules should not depend on low-level modules. Both should depend on abstractions (e.g., interfaces). Abstractions should not depend on details. Details (concrete implementations) should depend on abstractions.

This principle promotes loose coupling and makes the code more flexible and testable.

## Violation Example

High-level module directly depends on low-level module.

### JavaScript Violation

```javascript
class MySQLDatabase {
  connect() {
    console.log('Connecting to MySQL');
  }

  read() {
    return 'data from MySQL';
  }
}

class UserService {
  constructor() {
    this.database = new MySQLDatabase();
  }

  getUser() {
    this.database.connect();
    return this.database.read();
  }
}
```

### Java Violation

```java
public class MySQLDatabase {
    public void connect() {
        System.out.println("Connecting to MySQL");
    }

    public String read() {
        return "data from MySQL";
    }
}

public class UserService {
    private MySQLDatabase database;

    public UserService() {
        this.database = new MySQLDatabase();
    }

    public String getUser() {
        database.connect();
        return database.read();
    }
}
```

## Correct Implementation

Depend on abstractions. Use dependency injection to provide concrete implementations.

### JavaScript Example

```javascript
class Database {
  connect() {
    throw new Error('connect must be implemented');
  }

  read() {
    throw new Error('read must be implemented');
  }
}

class MySQLDatabase extends Database {
  connect() {
    console.log('Connecting to MySQL');
  }

  read() {
    return 'data from MySQL';
  }
}

class MongoDatabase extends Database {
  connect() {
    console.log('Connecting to MongoDB');
  }

  read() {
    return 'data from MongoDB';
  }
}

class UserService {
  constructor(database) {
    this.database = database;
  }

  getUser() {
    this.database.connect();
    return this.database.read();
  }
}

// Usage
const mysqlService = new UserService(new MySQLDatabase());
console.log(mysqlService.getUser());

const mongoService = new UserService(new MongoDatabase());
console.log(mongoService.getUser());
```

### Java Example

```java
public interface Database {
    void connect();
    String read();
}

public class MySQLDatabase implements Database {
    @Override
    public void connect() {
        System.out.println("Connecting to MySQL");
    }

    @Override
    public String read() {
        return "data from MySQL";
    }
}

public class MongoDatabase implements Database {
    @Override
    public void connect() {
        System.out.println("Connecting to MongoDB");
    }

    @Override
    public String read() {
        return "data from MongoDB";
    }
}

public class UserService {
    private Database database;

    public UserService(Database database) {
        this.database = database;
    }

    public String getUser() {
        database.connect();
        return database.read();
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        UserService mysqlService = new UserService(new MySQLDatabase());
        System.out.println(mysqlService.getUser());

        UserService mongoService = new UserService(new MongoDatabase());
        System.out.println(mongoService.getUser());
    }
}