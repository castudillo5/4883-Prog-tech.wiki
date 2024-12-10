# **Inheritance**

## **Definition**
**Inheritance** is a fundamental concept in Object-Oriented Programming (OOP) that allows a class (called a subclass or derived class) to inherit properties and methods from another class (called a superclass or base class). This allows for code reuse, making it easier to maintain and extend programs.

In inheritance:
- The derived class inherits the attributes and behaviors (methods) of the base class.
- The derived class can also have additional attributes and methods, or override methods from the base class to provide specific behavior.

---

## **Types of Inheritance**
1. **Single Inheritance**: A derived class inherits from a single base class.
2. **Multiple Inheritance**: A derived class inherits from more than one base class.
3. **Multilevel Inheritance**: A class is derived from another derived class.
4. **Hierarchical Inheritance**: Multiple derived classes inherit from a single base class.
5. **Hybrid Inheritance**: A combination of two or more types of inheritance.

---

## **Code Example (C++)**

Here’s an example demonstrating inheritance in C++:

### **Single Inheritance Example**

```cpp
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    void speak() {
        cout << "Animal makes a sound!" << endl;
    }
};

// Derived class
class Dog : public Animal {
public:
    void speak() {
        cout << "Dog barks!" << endl;
    }
};

int main() {
    Animal animal;
    Dog dog;

    animal.speak();  // Base class method
    dog.speak();     // Derived class method

    return 0;
}
