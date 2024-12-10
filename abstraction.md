# Abstraction

## Definition
**Abstraction** is the process of hiding implementation details and exposing only the essential features of an object. It helps simplify complex systems by focusing on what an object does rather than how it does it.

---

## Key Characteristics
| Feature                        | Description                                                                 |
|--------------------------------|-----------------------------------------------------------------------------|
| Implementation Details Hidden  | Only relevant details are exposed to the user; implementation is concealed. |
| Focus                          | Emphasizes **what** an object does, not **how** it does it.                 |
| Achieved Through               | Abstract classes, interfaces, and access specifiers (`public`, `private`, `protected`). |

---

## Code Example

### Abstraction in C++
```cpp
#include <iostream>
#include <string>
using namespace std;

// Abstract class
class Vehicle {
public:
    // Pure virtual function (abstract method)
    virtual void startEngine() = 0;

    // Concrete method
    void displayType() {
        cout << "This is a vehicle." << endl;
    }

    virtual ~Vehicle() {}
};

// Concrete class inheriting from Vehicle
class Car : public Vehicle {
public:
    void startEngine() override {
        cout << "Car engine started!" << endl;
    }
};

// Concrete class inheriting from Vehicle
class Motorcycle : public Vehicle {
public:
    void startEngine() override {
        cout << "Motorcycle engine started!" << endl;
    }
};

int main() {
    Vehicle* myCar = new Car();
    Vehicle* myMotorcycle = new Motorcycle();

    myCar->displayType();
    myCar->startEngine();

    myMotorcycle->displayType();
    myMotorcycle->startEngine();

    delete myCar;
    delete myMotorcycle;

    return 0;
}
