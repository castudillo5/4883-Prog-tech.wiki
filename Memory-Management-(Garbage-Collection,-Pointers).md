# **Memory Management (Garbage Collection, Pointers)**

## **Definition**
**Memory management** in programming involves the allocation, usage, and deallocation of memory resources. It ensures that a program uses memory efficiently without memory leaks or crashes. In Object-Oriented Programming (OOP), memory management can be divided into two primary concepts: **garbage collection** and **pointers**.

- **Garbage Collection**: An automatic process by which the runtime environment reclaims memory that is no longer in use by the program.
- **Pointers**: Variables that store memory addresses. Pointers provide direct access to memory, allowing developers to manage memory explicitly, allocate and deallocate memory dynamically.

---

## **Key Concepts**

### **Garbage Collection**
Garbage collection (GC) is a feature of some programming languages (like Java and Python) that automatically manages memory. It detects and removes objects that are no longer reachable or needed, freeing up memory that was previously allocated. In languages that support garbage collection, developers don't need to manually deallocate memory, reducing the risk of memory leaks.

### **Pointers**
In languages like C++, **pointers** are variables that store the memory address of another variable. Pointers allow for efficient memory usage and dynamic memory allocation, but they also require careful handling to avoid memory corruption, memory leaks, and segmentation faults.

---

## **Code Example (C++)**

Here’s an example demonstrating memory management using pointers in C++:

### **Using Pointers**

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string model;
public:
    Car(string m) : model(m) {}
    void display() {
        cout << "Car Model: " << model << endl;
    }
};

int main() {
    // Using a pointer to dynamically allocate memory
    Car* carPtr = new Car("Toyota");

    // Accessing the object using the pointer
    carPtr->display();

    // Deallocating memory to avoid memory leaks
    delete carPtr;

    return 0;
}
