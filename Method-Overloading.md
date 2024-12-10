# **Method Overloading**

## **Definition**
**Method overloading** is a feature in object-oriented programming where multiple methods in the same class have the same name but different parameter lists (either different number or type of parameters). The return type of the methods can be the same or different. The appropriate method is chosen based on the number and type of arguments passed during method invocation.

Overloading allows a class to perform similar operations on different types of data, making the code more readable and reusable.

---

## **Key Points**
1. **Same Method Name**: The overloaded methods share the same name but differ in their parameters.
2. **Different Parameters**: The parameters must differ in type, number, or both.
3. **Compile-time Polymorphism**: Method overloading is a form of compile-time polymorphism, as the compiler determines which method to call based on the method signature.

---

## **Code Example (C++)**

Here’s an example demonstrating method overloading in C++:

```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    // Method to add two integers
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded method to add three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }

    // Overloaded method to add two doubles
    double add(double a, double b) {
        return a + b;
    }
};

int main() {
    Calculator calc;

    // Calling overloaded methods
    cout << "Sum of two integers: " << calc.add(5, 3) << endl;
    cout << "Sum of three integers: " << calc.add(5, 3, 2) << endl;
    cout << "Sum of two doubles: " << calc.add(5.5, 3.2) << endl;

    return 0;
}
