# **Classes and Objects**

## **Definition**
In object-oriented programming (OOP), a **class** is a blueprint for creating objects. It defines the properties (attributes) and behaviors (methods) that the objects created from it will have. An **object** is an instance of a class and represents a specific entity with its own values for the properties defined in the class.

## **Key Features**
- **Class**: Defines the structure and behavior of objects.
- **Object**: A specific instance of a class with its own data.
- **Constructor**: A special method used to initialize an object when it is created.
- **Methods**: Functions defined inside the class that describe the behaviors of the objects.

## **Code Example (C++)**

Here’s an example of how to define a class and create objects in C++:

```cpp
#include <iostream>
using namespace std;

// Define the class
class Car {
private:
    string brand;
    int speed;

public:
    // Constructor to initialize the object
    Car(string carBrand, int carSpeed) {
        brand = carBrand;
        speed = carSpeed;
    }

    // Method to display car details
    void display() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }

    // Method to accelerate
    void accelerate(int increment) {
        speed += increment;
        cout << "New speed: " << speed << " km/h" << endl;
    }
};

int main() {
    // Create objects of the Car class
    Car car1("Toyota", 120);
    Car car2("Honda", 150);

    // Call methods on the objects
    car1.display();
    car1.accelerate(20);

    car2.display();
    car2.accelerate(30);

    return 0;
}
