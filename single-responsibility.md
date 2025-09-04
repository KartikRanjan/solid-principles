# Single Responsibility Principle (SRP)

The Single Responsibility Principle states that a class should have only one reason to change, meaning it should have only one job or responsibility. This helps in making the code more maintainable, testable, and easier to understand.

## Violation Example

When a class handles multiple responsibilities, it becomes harder to maintain because changes in one responsibility might affect others.

### JavaScript Violation

```javascript
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  saveToDatabase() {
    // Logic to save user to database
    console.log(`Saving ${this.name} to database`);
  }

  sendEmail() {
    // Logic to send email
    console.log(`Sending email to ${this.email}`);
  }
}
```

### Java Violation

```java
public class User {
    private String name;
    private String email;

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public void saveToDatabase() {
        // Logic to save user to database
        System.out.println("Saving " + name + " to database");
    }

    public void sendEmail() {
        // Logic to send email
        System.out.println("Sending email to " + email);
    }
}
```

## Correct Implementation

Separate the responsibilities into different classes.

### JavaScript Example

```javascript
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }
}

class UserRepository {
  save(user) {
    // Logic to save user to database
    console.log(`Saving ${user.name} to database`);
  }
}

class EmailService {
  sendEmail(user) {
    // Logic to send email
    console.log(`Sending email to ${user.email}`);
  }
}
```

### Java Example

```java
public class User {
    private String name;
    private String email;

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public String getName() {
        return name;
    }

    public String getEmail() {
        return email;
    }
}

public class UserRepository {
    public void save(User user) {
        // Logic to save user to database
        System.out.println("Saving " + user.getName() + " to database");
    }
}

public class EmailService {
    public void sendEmail(User user) {
        // Logic to send email
        System.out.println("Sending email to " + user.getEmail());
    }
}