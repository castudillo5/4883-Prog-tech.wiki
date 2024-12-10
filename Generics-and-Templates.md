# **Generics and Templates**

## **Definition**
In C++, **templates** are a feature that allows functions and classes to operate with generic types. This enables the creation of reusable code that can work with any data type. Templates are commonly used to implement **generic programming**, where algorithms and data structures can work with different types without being rewritten for each type.

Templates come in two main forms:
1. **Function Templates**: Allows you to create functions that can accept any data type.
2. **Class Templates**: Allows you to create classes that can operate with any data type.

---

## **Key Features**
1. **Code Reusability**: Templates allow you to write code that works with any data type, reducing redundancy.
2. **Type Safety**: Templates provide type safety because the compiler checks types at compile time.
3. **Flexibility**: Templates can be used with any class, struct, or built-in data type.

---

## **Code Example (C++)**

### **Function Template**
Here is an example of a function template that adds two numbers:

```cpp
#include <iostream>
using namespace std;

// Function template
template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << "Sum of integers: " << add(10, 20) << endl;
    cout << "Sum of doubles: " << add(10.5, 20.3) << endl;

    return 0;
}
