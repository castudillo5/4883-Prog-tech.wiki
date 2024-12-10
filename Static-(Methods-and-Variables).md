# **Static Methods and Variables in OOP**

## **Definition**
In Object-Oriented Programming (OOP), the `static` keyword is used to define methods and variables that are associated with the class itself rather than with instances of the class. This means that static members belong to the class and can be accessed without creating an object of the class.

Static methods and variables are typically used for functionality or data that should be shared across all instances of the class, rather than being specific to any one instance.

---

## **Key Points**
1. **Static Variables**
   - Static variables are shared by all instances of a class.
   - They are initialized only once and retain their value across function calls and instances.
   - They can be accessed using the class name or via an instance of the class.

2. **Static Methods**
   - Static methods can be called without creating an object of the class.
   - They can only access static variables and other static methods. They cannot access instance variables or instance methods.
   - Static methods are useful for utility functions that don't require access to instance-specific data.

---

## **Static Variables**

### **Key Points**:
- A static variable is declared inside a class using the `static` keyword.
- Static variables are common across all instances of the class; changing the value of a static variable affects all instances.
- They are typically used to store values that should be consistent across instances, like a counter or shared configuration data.

#### **Code Example (C++)**

```cpp
#include <iostream>
using namespace std;

class Counter {
public:
    static int count;  // Static variable

    Counter() {
        count++;  // Incrementing the static variable for each instance created
    }

    static void displayCount() {
        cout << "Total count: " << count << endl;
    }
};

// Initialize static variable
int Counter::count = 0;

int main() {
    Counter c1;
    Counter c2;
    Counter c3;

    // Accessing static method without creating an instance
    Counter::displayCount();  // Outputs: Total count: 3

    return 0;
}
