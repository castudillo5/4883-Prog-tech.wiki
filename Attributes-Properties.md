# **Attributes / Properties**

## **Definition**
In Object-Oriented Programming, **attributes** (also called properties) are variables defined within a class that hold data specific to an object. They describe the characteristics or state of an object and are used to encapsulate data within a class.

---

## **Key Features**
1. **Encapsulation**: Attributes are often declared as private or protected and accessed using getter and setter methods.
2. **Instance-Specific**: Attributes are specific to an object instance unless declared as `static` (class-level properties).
3. **Initialization**: Attributes are usually initialized using constructors.

---

## **Types of Attributes**
1. **Instance Attributes**: Unique to each object and defined in the constructor or class methods.
2. **Class Attributes**: Shared across all objects of the class and defined directly in the class scope.

---

## **Code Example (C++)**
Below is an example demonstrating the use of attributes in a class:

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string brand;  // Attribute (private): Encapsulated data
    int speed;     // Attribute (private): Encapsulated data

public:
    // Constructor to initialize attributes
    Car(string carBrand, int carSpeed) {
        brand = carBrand;
        speed = carSpeed;
    }

    // Getter method for brand
    string getBrand() {
        return brand;
    }

    // Setter method for brand
    void setBrand(string carBrand) {
        brand = carBrand;
    }

    // Getter method for speed
    int getSpeed() {
        return speed;
    }

    // Setter method for speed
    void setSpeed(int carSpeed) {
        speed = carSpeed;
    }

    // Display car details
    void display() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};

int main() {
    // Create an object of the Car class
    Car car1("Toyota", 120);

    // Access attributes using methods
    car1.display();
    car1.setSpeed(150);
    car1.display();

    return 0;
}
