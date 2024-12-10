# **Method**

## **Definition**
A **method** is a function that is defined within a class in object-oriented programming. Methods are used to define the behavior of an object and can operate on the instance variables (attributes) of the class. Methods are invoked on objects or classes and can perform actions like modifying the object's state or returning a value.

In OOP, methods are integral to an object's functionality, and their primary purpose is to manipulate or retrieve the data associated with an object.

---

## **Key Points**
1. **Functionality**: A method contains the logic that operates on an object’s attributes or performs specific actions.
2. **Access Modifiers**: Methods can have access modifiers (`public`, `private`, `protected`) to control their visibility.
3. **Return Type**: Methods can return values (e.g., `int`, `string`, etc.) or be void if they do not return anything.
4. **Parameters**: Methods may accept parameters that are used in the execution of their logic.
5. **Static and Instance Methods**: Static methods are called on the class itself, while instance methods are called on objects created from the class.

---

## **Code Example (C++)**

Here’s an example demonstrating a method in C++:

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string model;
    int year;

public:
    // Constructor
    Car(string m, int y) : model(m), year(y) {}

    // Method to display car details
    void displayDetails() {
        cout << "Car Model: " << model << ", Year: " << year << endl;
    }

    // Method to calculate the age of the car
    int calculateAge(int currentYear) {
        return currentYear - year;
    }
};

int main() {
    // Creating an object of the Car class
    Car car1("Toyota", 2020);

    // Calling methods on the object
    car1.displayDetails();
    cout << "Car Age: " << car1.calculateAge(2024) << " years" << endl;

    return 0;
}
