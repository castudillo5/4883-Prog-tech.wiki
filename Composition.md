# **Composition**

## **Definition**
In object-oriented programming (OOP), **composition** is a design principle where a class is made up of one or more objects of other classes. It allows for creating complex objects by combining simpler ones, enabling a "has-a" relationship between objects.

For example:
- A car **has-a** engine.
- A person **has-a** address.

---

## **Key Features**
1. **"Has-a" Relationship**: Composition represents a relationship where one class contains an instance of another.
2. **Encapsulation**: The contained objects are typically private members of the containing class.
3. **Reusability**: Composition promotes reusability by combining existing classes to create new functionality.
4. **Flexibility**: It is more flexible than inheritance, as it allows dynamic changes to behavior at runtime.

---

## **Code Example (C++)**

Here’s an example demonstrating composition in C++:

```cpp
#include <iostream>
#include <string>
using namespace std;

// Component class
class Engine {
private:
    string type;

public:
    Engine(string engineType) : type(engineType) {}

    void start() {
        cout << "Engine (" << type << ") is starting..." << endl;
    }
};

// Composite class
class Car {
private:
    string brand;
    Engine engine; // Composition: Car "has-a" Engine

public:
    Car(string carBrand, string engineType) : brand(carBrand), engine(engineType) {}

    void drive() {
        cout << brand << " is ready to drive!" << endl;
        engine.start(); // Delegating to the Engine object
    }
};

int main() {
    // Create a Car object with an Engine
    Car myCar("Toyota", "V8");
    myCar.drive();

    return 0;
}
