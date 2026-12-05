# Design Notes

## Why ArrayList Instead of Array

ArrayList can dynamically grow and shrink.

Arrays have fixed size, therefore ArrayList is more suitable for storing students, courses and enrollments whose counts are unknown.

## Where Static Was Used

IdGenerator uses static fields and static methods.

This ensures one shared counter is maintained for all entities and IDs remain unique.

## Where Inheritance Was Used

Person is the parent class.

Student and Trainer extend Person.

Benefits:

- Reuse common attributes
- Reduce duplicate code
- Easier maintenance
- Demonstrate polymorphism through method overriding
