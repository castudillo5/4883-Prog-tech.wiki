# **SOLID Principles**

## **Definition**
The **SOLID principles** are a set of five design principles that help create more maintainable, flexible, and scalable object-oriented software systems. These principles were introduced by **Robert C. Martin** (Uncle Bob) and are widely recognized as foundational best practices in software design. They aim to reduce complexities and dependencies in code, improving readability, and making it easier to modify and extend systems.

---

## **The Five SOLID Principles**
1. **Single Responsibility Principle (SRP)**
2. **Open/Closed Principle (OCP)**
3. **Liskov Substitution Principle (LSP)**
4. **Interface Segregation Principle (ISP)**
5. **Dependency Inversion Principle (DIP)**

---

## **1. Single Responsibility Principle (SRP)**
A class should have **only one reason to change**, meaning it should have only one job or responsibility. By following SRP, we ensure that classes are focused on a single concern, making them easier to understand and maintain.

### **Key Points:**
- If a class has multiple responsibilities, it becomes more difficult to modify or extend without affecting unrelated functionality.
- Each class should encapsulate a single responsibility, allowing changes to one responsibility without impacting others.

#### **Example:**
A class managing both customer information and logging activities violates SRP. It should be split into two classes: one for managing customer data and one for handling logs.

---

## **2. Open/Closed Principle (OCP)**
Software entities (classes, modules, functions) should be **open for extension but closed for modification**. This means that you should be able to add new functionality to a class without changing its existing code.

### **Key Points:**
- This principle encourages using inheritance, interfaces, and abstract classes to allow the extension of behavior without altering existing code.
- It helps in making code more flexible and less prone to bugs when new features are added.

#### **Example:**
You have a base class `Shape` with a method `area()`. To add new shape types (e.g., `Circle`, `Rectangle`), you should extend the `Shape` class without changing the existing code in the `Shape` class itself.

---

## **3. Liskov Substitution Principle (LSP)**
Objects of a superclass should be replaceable with objects of a subclass without affecting the correctness of the program. In other words, if a class `B` is a subclass of class `A`, then an object of type `A` should be able to be replaced with an object of type `B` without breaking the behavior of the program.

### **Key Points:**
- Subtypes must behave in such a way that their behavior does not alter the expected behavior of the parent type.
- Ensures that derived classes can be used interchangeably with their base class without introducing errors or inconsistencies.

#### **Example:**
If you have a class `Bird` and a subclass `Penguin`, the `Penguin` class should not violate any expectations of the `Bird` class, such as flying. If penguins can’t fly, then it may require reconsidering the design (e.g., separating flight behavior into another class or interface).

---

## **4. Interface Segregation Principle (ISP)**
Clients should not be forced to depend on interfaces they do not use. This principle suggests breaking down large, complex interfaces into smaller, more specific ones that clients can implement based on their needs.

### **Key Points:**
- Avoid creating "fat" interfaces that try to force classes to implement methods they don’t need.
- A class should only implement the methods that are relevant to its behavior.

#### **Example:**
If you have an interface `Machine` with methods `print()`, `scan()`, and `fax()`, a `Printer` class should not be forced to implement `scan()` or `fax()` methods if it only supports printing.

---

## **5. Dependency Inversion Principle (DIP)**
High-level modules should not depend on low-level modules. Both should depend on abstractions (e.g., interfaces or abstract classes). Furthermore, abstractions should not depend on details. Details (concrete implementations) should depend on abstractions.

### **Key Points:**
- It separates high-level and low-level modules by introducing interfaces or abstract classes.
- This principle reduces the coupling between different modules, making it easier to change or extend the software without breaking other parts of the system.

#### **Example:**
Instead of a `PaymentProcessor` class depending directly on a `CreditCardPayment` class, it should depend on an abstract `PaymentMethod` interface. Then, `CreditCardPayment` and other payment methods (e.g., `PayPalPayment`) can implement this interface, allowing you to easily add new payment types without modifying the `PaymentProcessor` class.

---

## **Code Example (C++)**

Here’s an example that demonstrates how SOLID principles can be applied in a C++ program:

```cpp
#include <iostream>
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
    virtual double area() = 0;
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

// Dependency Inversion Principle (DIP)
class PaymentMethod {
public:
    virtual void processPayment() = 0;
};

class CreditCardPayment : public PaymentMethod {
public:
    void processPayment() override {
        cout << "Processing credit card payment..." << endl;
    }
};

class PaymentProcessor {
private:
    PaymentMethod* paymentMethod;
public:
    PaymentProcessor(PaymentMethod* pm) : paymentMethod(pm) {}
    void makePayment() {
        paymentMethod->processPayment();
    }
};

int main() {
    Logger logger;
    logger.log("User created.");

    User user("John Doe");
    cout << "User name: " << user.getName() << endl;

    // Shape example (OCP)
    Shape* shape1 = new Circle(5.0);
    Shape* shape2 = new Rectangle(4.0, 6.0);
    cout << "Circle area: " << shape1->area() << endl;
    cout << "Rectangle area: " << shape2->area() << endl;

    // Payment example (DIP)
    PaymentMethod* payment = new CreditCardPayment();
    PaymentProcessor processor(payment);
    processor.makePayment();

    delete shape1;
    delete shape2;
    delete payment;

    return 0;
}
