# **UML Diagrams and Modeling in OOP**

## **Definition**
**UML (Unified Modeling Language)** is a standardized modeling language used in object-oriented software engineering to visualize, specify, construct, and document the structure and behavior of a system. UML diagrams provide a blueprint of the system’s architecture and serve as a means of communication among developers, architects, and stakeholders.

In OOP, UML diagrams help visualize classes, objects, relationships, and interactions between components of a system.

---

## **Common UML Diagrams**

1. **Class Diagram**
2. **Sequence Diagram**
3. **Use Case Diagram**
4. **Object Diagram**
5. **Activity Diagram**
6. **State Diagram**
7. **Component Diagram**
8. **Deployment Diagram**

---

## **1. Class Diagram**

### **Definition**
A **Class Diagram** represents the static structure of a system, showing the system’s classes, their attributes, methods, and the relationships between the classes. This is the most commonly used diagram in OOP as it helps model the system's core structure.

### **Key Elements**:
- **Classes**: Represented by rectangles containing the class name, attributes (fields), and methods (functions).
- **Relationships**:
  - **Association**: Shows a relationship between classes (e.g., a `Student` is associated with a `Course`).
  - **Inheritance (Generalization)**: Represented by a solid line with a triangle at the subclass end. It shows that a subclass inherits from a superclass.
  - **Aggregation**: A specialized form of association, where a class is part of another but can exist independently.
  - **Composition**: A stronger form of aggregation where the child cannot exist without the parent.

#### **Example (Class Diagram)**:
```plaintext
+-------------------+           +---------------------+
|     Customer      |<--------->|       Address       |
+-------------------+           +---------------------+
| - name: String     |           | - street: String    |
| - age: int         |           | - city: String      |
+-------------------+           +---------------------+
| + getName()        |           | + getStreet()       |
| + getAge()         |           | + getCity()         |
+-------------------+           +---------------------+
