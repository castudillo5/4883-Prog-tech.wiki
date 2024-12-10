# **Constructors and Destructors**

## **Definition**
- **Constructor**: A constructor is a special member function of a class that is automatically invoked when an object of the class is created. It is used to initialize the object and its members.
- **Destructor**: A destructor is a special member function of a class that is automatically invoked when an object of the class is destroyed. It is used to release resources or perform cleanup tasks.

---

## **Key Features**

### **Constructors**
1. Same name as the class.
2. No return type (not even `void`).
3. Can be overloaded (multiple constructors with different parameters).
4. Automatically called when an object is created.

### **Destructors**
1. Same name as the class, preceded by a tilde (`~`).
2. No return type and cannot take arguments.
3. Cannot be overloaded (only one destructor per class).
4. Automatically called when an object goes out of scope or is explicitly deleted.

---

## **Code Example (C++)**

Here’s an example demonstrating the use of constructors and destructors in C++:

```cpp
#include <iostream>
#include <string>
using namespace std;

class Person {
private:
    string name;
    int age;

public:
    // Constructor
    Person(string personName, int personAge) {
        name = personName;
        age = personAge;
        cout << "Constructor called for " << name << endl;
    }

    // Destructor
    ~Person() {
        cout << "Destructor called for " << name << endl;
    }

    // Member function
    void display() {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

int main() {
    // Creating an object
    Person p1("Alice", 25);

    // Using the object
    p1.display();

    // Object goes out of scope, and destructor is called automatically
    return 0;
}
