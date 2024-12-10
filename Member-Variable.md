# **Member Variable**

## **Definition**
A **member variable** is a variable that is defined within a class and is part of the class's state. It can be either an **instance variable** (specific to each instance of the class) or a **class variable** (shared among all instances of the class). Member variables store data or properties that are associated with the class and its objects.

In OOP, member variables are used to define the characteristics of an object. These variables can have different access levels, such as `public`, `private`, or `protected`, to control access to the data.

---

## **Key Features**
1. **Instance vs. Class Variables**: Member variables can be instance variables (unique to each object) or class variables (shared by all objects of the class).
2. **State Representation**: Member variables are used to represent the state of an object or class.
3. **Access Modifiers**: Access to member variables can be controlled using access modifiers like `public`, `private`, and `protected`.

---

## **Code Example (C++)**

Here’s an example demonstrating the use of member variables in C++:

```cpp
#include <iostream>
using namespace std;

class Car {
public:
    string model;  // Member variable (instance variable)
    int year;      // Member variable (instance variable)

    // Constructor
    Car(string m, int y) : model(m), year(y) {}

    // Method to display car details
    void displayDetails() {
        cout << "Car Model: " << model << ", Year: " << year << endl;
    }
};

int main() {
    // Creating objects of Car class
    Car car1("Toyota", 2020);
    Car car2("Honda", 2022);

    // Displaying details of each car
    car1.displayDetails();
    car2.displayDetails();

    return 0;
}
