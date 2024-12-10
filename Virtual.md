# **Virtual Methods and Variables in OOP**

## **Definition**
In Object-Oriented Programming (OOP), the **virtual** keyword is used to declare methods or variables that can be overridden by derived classes. The main purpose of using virtual methods is to enable **runtime polymorphism**, where the method that gets executed is determined at runtime based on the actual object type, not the type of reference or pointer.

### **Key Points**:
- **Virtual Methods**: A method in a base class that is declared with the `virtual` keyword and is intended to be overridden in derived classes.
- **Overriding**: A derived class can provide its own implementation of a virtual method, replacing the base class version.
- **Virtual Variables**: In most OOP languages (like C++), virtual variables themselves cannot be overridden, but they can be used in conjunction with virtual methods to provide dynamic behavior.

---

## **Virtual Methods**

### **Key Points**:
- A method in a base class is declared as `virtual` to allow subclasses to override it.
- At runtime, when a method is called on a base class reference or pointer, the actual method invoked will be the one in the derived class, if overridden.
- Virtual methods are crucial for achieving polymorphic behavior in object-oriented systems.

#### **Code Example (C++)**

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    // Virtual method
    virtual void sound() {
        cout << "Animal makes a sound" << endl;
    }
};

class Dog : public Animal {
public:
    // Overriding the virtual method
    void sound() override {
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    // Overriding the virtual method
    void sound() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* animal1 = new Dog();
    Animal* animal2 = new Cat();

    // Call the sound method dynamically based on object type
    animal1->sound();  // Outputs: Dog barks
    animal2->sound();  // Outputs: Cat meows

    delete animal1;
    delete animal2;

    return 0;
}

