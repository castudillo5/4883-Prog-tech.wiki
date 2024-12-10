# **Multiple Inheritance**

## **Definition**
**Multiple inheritance** is a feature in object-oriented programming where a class can inherit properties and behaviors from more than one base class. This allows the derived class to combine the functionalities of multiple base classes into one.

While multiple inheritance provides flexibility and allows for code reuse, it can lead to complexities and issues like the **diamond problem**, where a class inherits from two classes that have a common ancestor. Some languages, like C++, support multiple inheritance, while others, like Java, use interfaces to avoid the issues associated with multiple inheritance.

---

## **Key Points**
1. **Inheritance from Multiple Classes**: A subclass can inherit from more than one superclass.
2. **Combining Behaviors**: The derived class can combine the features of multiple base classes.
3. **Diamond Problem**: A problem that occurs when a class inherits from two classes that have a common ancestor, leading to ambiguity in the inherited properties and methods.

---

## **Code Example (C++)**

Here’s an example demonstrating multiple inheritance in C++:

```cpp
#include <iostream>
using namespace std;

// Base class 1
class Animal {
public:
    void eat() {
        cout << "Eating..." << endl;
    }
};

// Base class 2
class Bird {
public:
    void fly() {
        cout << "Flying..." << endl;
    }
};

// Derived class
class Bat : public Animal, public Bird {
public:
    void sleep() {
        cout << "Sleeping..." << endl;
    }
};

int main() {
    Bat bat;
    bat.eat();   // Inherited from Animal
    bat.fly();   // Inherited from Bird
    bat.sleep(); // Specific to Bat

    return 0;
}
