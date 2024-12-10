# **Object-Oriented Design Principles**

## **Definition**
Object-Oriented Design (OOD) principles are a set of guidelines that help in designing software systems in an object-oriented way. These principles emphasize reusability, modularity, flexibility, and maintainability. By following these principles, developers can create more structured, scalable, and easier-to-maintain systems.

The most well-known object-oriented design principles include:
1. **SOLID Principles**
2. **High Cohesion and Low Coupling**
3. **Encapsulation**
4. **Separation of Concerns**
5. **Favor Composition Over Inheritance**

---

## **Key Points**

### **1. SOLID Principles**
The SOLID principles are a set of five design principles that help developers build software that is easy to manage and extend:
- **S**: **Single Responsibility Principle (SRP)** – A class should have one and only one reason to change, meaning it should only have one job or responsibility.
- **O**: **Open/Closed Principle (OCP)** – Software entities (classes, modules, functions) should be open for extension but closed for modification. This allows new functionality to be added without altering existing code.
- **L**: **Liskov Substitution Principle (LSP)** – Objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the program.
- **I**: **Interface Segregation Principle (ISP)** – Clients should not be forced to depend on interfaces they do not use. It suggests that larger interfaces should be split into smaller, more specific ones.
- **D**: **Dependency Inversion Principle (DIP)** – High-level modules should not depend on low-level modules. Both should depend on abstractions (e.g., interfaces or abstract classes).

### **2. High Cohesion and Low Coupling**
- **High Cohesion**: Refers to the degree to which the elements of a class or module are related to each other. A class or module with high cohesion is one that focuses on a single responsibility or closely related responsibilities.
- **Low Coupling**: Refers to the degree to which one class or module depends on another. Low coupling means that a class or module should have minimal dependencies on other classes or modules, making the system easier to maintain and extend.

### **3. Encapsulation**
Encapsulation is the practice of bundling the data (attributes) and the methods (functions) that operate on the data into a single unit, or class. It restricts access to certain components of an object, making it easier to control changes and safeguard the object’s integrity.

### **4. Separation of Concerns**
Separation of concerns (SoC) is the practice of breaking down a system into distinct sections, where each section addresses a separate concern or responsibility. It helps in organizing code and promoting maintainability by keeping different aspects of the program separate.

### **5. Favor Composition Over Inheritance**
Rather than relying heavily on inheritance, it is often more flexible to use composition. Composition involves creating complex objects by combining simpler objects. This approach reduces the tight coupling and dependency found in inheritance hierarchies and allows for greater flexibility.

---

## **Code Example (C++)**

Here’s an example demonstrating some of the Object-Oriented Design principles:

```cpp
#include <iostream>
#include <string>
using namespace std;

// Single Responsibility Principle (SRP)
class Logger {
public:
    void log(string message) {
        cout << "Log: " << message << endl;
    }
};

class User {
private:
    string name;
public:
    User(string n) : name(n) {}
    string getName() { return name; }
};

// Open/Closed Principle (OCP)
class Shape {
public:
    virtual double area() = 0; // Abstract method
};

class Circle : public Shape {
private:
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() override { return 3.14 * radius * radius; }
};

class Rectangle : public Shape {
private:
    double width, height;
public:
    Rectangle(double w, double h) : width(w), height(h) {}
    double area() override { return width * height; }
};

int main() {
    Logger logger;
    logger.log("User created.");

    User user("John Doe");
    cout << "User name: " << user.getName() << endl;

    Shape* shape1 = new Circle(5.0);
    Shape* shape2 = new Rectangle(4.0, 6.0);
    
    cout << "Circle area: " << shape1->area() << endl;
    cout << "Rectangle area: " << shape2->area() << endl;

    delete shape1;
    delete shape2;

    return 0;
}
