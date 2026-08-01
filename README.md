# Tech Academy Management System

An Object-Oriented Java application for managing educational courses, built for **CSC113**, Information Technology Department, King Saud University (Phases 1 & 2).

Administrators can add, search, remove, and display Software, Hardware, and Robotics courses through a Swing GUI, with data persisted to disk between runs.

## Team

- Ghala Alharbi
- Sara Almazroa
- Wajd Alotaibi

Supervised by Dr. Sumayah Alrabiaah.

## OOP Concepts Applied

- **Interface** — `Evaluatable`, implemented by two unrelated classes (`Course`, `Instructor`)
- **Abstract class** — `Course` as the base blueprint
- **Inheritance (1st level)** — `SoftwareCourse`, `HardwareCourse` extend `Course`
- **Inheritance (2nd level)** — `RoboticsCourse` extends `HardwareCourse`
- **Polymorphism** — `calculatePrice()` overridden per subclass with different pricing logic
- **Composition** — `Syllabus` created inside the `Course` constructor
- **Aggregation** — `Instructor` passed independently into `Course`
- **Recursion** — `calculateTotalRevenue()` recursively sums course prices
- **Dynamic data structure** — custom `Node`-based linked list (Phase 2), replacing the fixed-size array from Phase 1
- **File persistence** — Java Serialization (`ObjectOutputStream`/`ObjectInputStream`) to save/load courses to a binary file
- **Exception handling** — custom checked exception `CourseNotFoundException`, plus `try/catch` validation (e.g. invalid course hours)
- **GUI** — Swing (`LoginFrame`, `TheFrame`) for login and course management screens

## Classes

| Class | Role |
|---|---|
| `Evaluatable` | Interface defining `evaluate()` |
| `Course` | Abstract base class (Serializable) |
| `SoftwareCourse` / `HardwareCourse` / `RoboticsCourse` | Course subclasses with custom pricing |
| `Syllabus` | Composed inside `Course` |
| `Instructor` | Aggregated by `Course` |
| `Node` | Linked-list node wrapping a `Course` |
| `TechAcademy` | Manages the linked list of courses: add, remove, search, save/load, total revenue |
| `CourseNotFoundException` | Custom checked exception for failed searches |
| `LoginFrame` | Swing welcome/login screen |
| `TheFrame` | Main GUI for course management |

## Running It

The project has no build file — compile and run the `.java` files in `src/` with a standard JDK:

```bash
cd src
javac *.java
java test.academyTest   # console version (Phase 1 entry point)
```

The Swing GUI entry point is `LoginFrame`.

## Files

- [`src/`](./src) — all Java source files + the app logo (`aaa.png`) used by the login screen
- [`Tech Academy Report.pdf`](./Tech%20Academy%20Report.pdf) — full project report (Phase 1 + Phase 2: design details, UML, sample runs, work distribution)

*Note: student ID numbers have been removed from the report before publishing.*
