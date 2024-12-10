# **Polymorphism in OOP**

## **Definition**
**Polymorphism** is one of the four fundamental principles of Object-Oriented Programming (OOP). It allows objects of different classes to be treated as objects of a common superclass. The two main types of polymorphism are:
1. **Compile-time Polymorphism** (also known as Static Polymorphism)
2. **Runtime Polymorphism** (also known as Dynamic Polymorphism)

Polymorphism enables objects to behave differently based on their actual types while using a common interface, making code more flexible and extensible.

---

## **Key Points**
1. **Compile-time Polymorphism**: Achieved through function overloading and operator overloading. The method or operator to be called is determined at compile time.
2. **Runtime Polymorphism**: Achieved through method overriding using inheritance and virtual functions. The method to be called is determined at runtime, based on the actual object type.

### **Compile-time Polymorphism**
- Occurs when the method call is resolved during the compilation.
- Commonly achieved via **Function Overloading** and **Operator Overloading**.

### **Runtime Polymorphism**
- Occurs when the method to be invoked is determined at runtime.
- Achieved via **Method Overriding** with **Virtual Functions**.

---

## **Code Example (C++)**

Here’s an example demonstrating **Runtime Polymorphism** using **Method Overriding**:

### **Runtime Polymorphism Example**
```cpp
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    // Virtual function to allow runtime polymorphism
    virtual void sound() {
        cout << "Some generic animal sound" << endl;
    }
};

// Derived class 1
class Dog : public Animal {
public:
    void sound() override {
        cout << "Bark" << endl;
    }
};

// Derived class 2
class Cat : public Animal {
public:
    void sound() override {
        cout << "Meow" << endl;
    }
};

int main() {
    // Base class pointer pointing to derived class objects
    Animal* animal1 = new Dog();
    Animal* animal2 = new Cat();

    // Calls overridden functions based on the actual object type
    animal1->sound();  // Outputs: Bark
    animal2->sound();  // Outputs: Meow

    delete animal1;
    delete animal2;

    return 0;
}
