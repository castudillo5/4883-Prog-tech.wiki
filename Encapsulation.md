# **Encapsulation**

## **Definition**
**Encapsulation** is one of the core principles of object-oriented programming (OOP). It is the process of bundling data (variables) and methods (functions) that operate on the data into a single unit (class) and restricting access to the internal representation of the object. This is achieved using access modifiers (e.g., `public`, `private`, and `protected`).

Encapsulation ensures that:
1. The internal state of an object is hidden from the outside.
2. The object’s state can only be modified through well-defined methods.

---

## **Key Features**
1. **Data Hiding**: Prevents direct access to the internal details of a class.
2. **Control Over Data**: Access to variables is managed through getter and setter methods.
3. **Improved Security**: Restricts unauthorized access to sensitive data.
4. **Ease of Maintenance**: Changes in implementation do not affect external code.

---

## **Code Example (C++)**

Here’s an example demonstrating encapsulation in C++:

```cpp
#include <iostream>
#include <string>
using namespace std;

class Employee {
private:
    string name; // Private member
    int age;     // Private member

public:
    // Setter for name
    void setName(string employeeName) {
        name = employeeName;
    }

    // Getter for name
    string getName() {
        return name;
    }

    // Setter for age
    void setAge(int employeeAge) {
        if (employeeAge > 0) {
            age = employeeAge;
        } else {
            cout << "Age must be positive!" << endl;
        }
    }

    // Getter for age
    int getAge() {
        return age;
    }

    // Display employee details
    void display() {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

int main() {
    Employee emp;

    // Setting values through setters
    emp.setName("John Doe");
    emp.setAge(30);

    // Getting and displaying values through getters
    cout << "Employee Name: " << emp.getName() << endl;
    cout << "Employee Age: " << emp.getAge() << endl;

    // Display employee details
    emp.display();

    return 0;
}
