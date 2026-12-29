# Employee Management System

University assignment by Mohamed Mahmoud Farouk.

A Java employee management system built as a university assignment to practice object-oriented programming concepts, including inheritance, polymorphism, abstraction and encapsulation.

## Classes

- `Employee`: Abstract parent class containing shared employee details and the `calculateSalary()` method.
- `CommissionEmployee`: Employee with a base salary and commission on sales.
- `MonthlyEmployee`: Employee receiving a fixed monthly salary.
- `HourlyEmployee`: Employee paid by the hour, with overtime above 40 hours paid at 1.5 times the regular rate.
- `Department`: Manages employees and calculates total payroll.
- `Gender`: Enum representing employee gender.
- `Main`: Demonstrates the system using sample data.
- `MainTest`: Runs executable tests using Java assertions.

## Requirements

- JDK 17 or later

## How to Run

Open a terminal in the project root directory and compile the source files:

```bash
javac -d out src/model/*.java src/Main.java src/test/MainTest.java
```

Run the demonstration:

```bash
java -cp out Main
```

Run the tests:

```bash
java -ea -cp out MainTest
```

## Note

The implementation was prepared based on the class names and project structure provided in the assignment.
