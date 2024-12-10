# **Friends**

## **Definition**
In C++, a **friend** is a function or a class that is granted access to the private and protected members of another class. By default, private and protected members are inaccessible to other classes and functions, but a friend can access them directly. Friend functions or classes can be used when you want to allow a specific external function or class to operate on an object without exposing those members to the outside world.

---

## **Key Features**
1. **Access to Private and Protected Members**: Friends bypass the access control mechanisms of classes.
2. **Not Inherited**: Friendship is not inherited; if a class is a friend of another class, its derived classes are not automatically friends.
3. **Declared Inside the Class**: Friendship is declared inside the class where access is granted.

---

## **Code Example (C++)**

Here’s an example demonstrating the use of friends in C++:

```cpp
#include <iostream>
using namespace std;

class Box {
private:
    double length;
    double width;

public:
    // Constructor
    Box(double l, double w) : length(l), width(w) {}

    // Friend function declaration
    friend void printDimensions(Box box);
};

// Friend function definition
void printDimensions(Box box) {
    cout << "Length: " << box.length << ", Width: " << box.width << endl;
}

int main() {
    Box box(10.5, 20.3);

    // Accessing private members via friend function
    printDimensions(box);

    return 0;
}
