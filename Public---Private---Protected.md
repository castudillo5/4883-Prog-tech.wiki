# **Public / Private / Protected in OOP**

## **Definition**
In Object-Oriented Programming (OOP), **access modifiers** are used to control the visibility and accessibility of class members (i.e., attributes and methods). The three main access modifiers are:
1. **Public**
2. **Private**
3. **Protected**

Each of these access modifiers defines the level of accessibility that other classes and functions have to the members of a class.

---

## **Key Points**
### **1. Public**
- Members declared as `public` are accessible from anywhere, including outside the class.
- Any function or object can directly access public members, making it the most permissive level of access.

#### **Use Cases**:
- Used for functions and data that are intended to be accessible to any other class or function.
- Often used for getter and setter functions.

### **2. Private**
- Members declared as `private` are accessible only within the class that declares them.
- Private members cannot be accessed directly by any code outside the class, including derived classes.

#### **Use Cases**:
- Used for implementation details that should be hidden from external code.
- Often used for internal data of the class that shouldn't be modified directly.

### **3. Protected**
- Members declared as `protected` are accessible within the class and by derived classes (subclasses), but not by outside classes.
- This is a middle ground between `public` and `private`, where derived classes can access the members but external code cannot.

#### **Use Cases**:
- Used when a class wants to allow its derived classes to access certain members, but not expose them to the general public.

---

## **Code Example (C++)**

Here's an example demonstrating the use of `public`, `private`, and `protected` access modifiers in C++:

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    int publicVar;  // Can be accessed from anywhere
    Base() : publicVar(10), privateVar(20), protectedVar(30) {}

    void showPublicVar() {
        cout << "Public variable: " << publicVar << endl;
    }

private:
    int privateVar;  // Can only be accessed within the class
    void showPrivateVar() {
        cout << "Private variable: " << privateVar << endl;
    }

protected:
    int protectedVar;  // Can be accessed within the class and derived classes
    void showProtectedVar() {
        cout << "Protected variable: " << protectedVar << endl;
    }
};

class Derived : public Base {
public:
    void accessProtected() {
        // Can access protectedVar because Derived is a subclass of Base
        cout << "Protected variable from derived class: " << protectedVar << endl;
    }
};

int main() {
    Base baseObj;
    Derived derivedObj;

    // Access public member directly
    baseObj.showPublicVar();
    cout << "Public variable directly: " << baseObj.publicVar << endl;

    // Cannot access private member directly from outside
    // baseObj.showPrivateVar();  // This would cause a compilation error

    // Cannot access protected member directly from outside
    // cout << "Protected variable directly: " << baseObj.protectedVar << endl;  // Compilation error

    // Access protected member from derived class
    derivedObj.accessProtected();

    return 0;
}
