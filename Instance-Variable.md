# **Instance Variable**

## **Definition**
An **instance variable** is a variable that is defined in a class but outside any method, constructor, or block. These variables are specific to each instance (object) of the class. Each object created from the class has its own copy of the instance variables. Instance variables are used to store the state of an object.

In contrast to **class variables** (which are shared among all instances of a class), **instance variables** are unique to each object.

---

## **Key Features**
1. **Object-Specific**: Each object has its own copy of instance variables.
2. **State Representation**: Instance variables are used to represent the state of an object.
3. **Lifetime**: Instance variables exist as long as the object exists.
4. **Access Modifiers**: Instance variables can have access modifiers (`public`, `private`, `protected`) to control visibility.

---

## **Code Example (C++)**

Here’s an example demonstrating the use of instance variables in C++:

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string model;  // Instance variable
    int year;      // Instance variable

public:
    // Constructor
    Car(string m, int y) : model(m), year(y) {}

    // Method to display the car details
    void displayDetails() {
        cout << "Car Model: " << model << ", Year: " << year << endl;
    }
};

int main() {
    // Creating two objects with different state
    Car car1("Toyota", 2020);
    Car car2("Honda", 2022);

    // Displaying the details of each object
    car1.displayDetails();
    car2.displayDetails();

    return 0;
}
