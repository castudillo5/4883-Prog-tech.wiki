# Abstract Classes and Interfaces

## Definition
An **abstract class** is a class that cannot be instantiated and is designed to be subclassed. It can contain abstract methods (without implementation) and concrete methods (with implementation). An **interface** is a blueprint for a class that specifies methods but does not provide their implementation.

## Differences Between Abstract Classes and Interfaces
| Feature               | Abstract Class             | Interface                     |
|-----------------------|---------------------------|-------------------------------|
| Methods               | Can have abstract and concrete methods | Can only have abstract methods (until Java 8+) |
| Multiple Inheritance  | Not supported             | Supported                     |
| Variables             | Can have instance variables | Only static and final variables |

## Code Example
### #include <iostream>
using namespace std;

// Abstract class
class Animal {
public:
    virtual void makeSound() = 0; // Pure virtual function
    void sleep() {
        cout << "Sleeping..." << endl;
    }
};

// Derived class
class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Woof" << endl;
    }
};

int main() {
    Animal* myDog = new Dog();
    myDog->makeSound(); // Output: Woof
    myDog->sleep();     // Output: Sleeping...
    delete myDog;
    return 0;
}
