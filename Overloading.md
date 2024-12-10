# **Overloading in OOP**

## **Definition**
**Overloading** refers to the ability to define multiple functions or operators with the same name but with different parameters or signatures. There are two main types of overloading in Object-Oriented Programming (OOP):
1. **Function Overloading**
2. **Operator Overloading**

Overloading allows developers to write more concise and readable code, especially when different functions or operations logically perform the same action but on different types of data.

---

## **Types of Overloading**

### **1. Function Overloading**
Function overloading occurs when two or more functions in the same scope have the same name but different parameter types, number of parameters, or both. The compiler differentiates between these functions based on their signatures.

#### **Key Points:**
- Overloaded functions must differ in the number or type of their parameters.
- Return type alone cannot be used to differentiate overloaded functions.
- Function overloading helps in simplifying code by using the same name for functions that perform similar tasks.

#### **Code Example (Function Overloading in C++)**

```cpp
#include <iostream>
using namespace std;

class Print {
public:
    // Function to print an integer
    void display(int num) {
        cout << "Integer: " << num << endl;
    }

    // Function to print a double
    void display(double num) {
        cout << "Double: " << num << endl;
    }

    // Function to print a string
    void display(string text) {
        cout << "String: " << text << endl;
    }
};

int main() {
    Print printObj;
    
    printObj.display(5);        // Calls the integer version
    printObj.display(3.14);     // Calls the double version
    printObj.display("Hello"); // Calls the string version
    
    return 0;
}
