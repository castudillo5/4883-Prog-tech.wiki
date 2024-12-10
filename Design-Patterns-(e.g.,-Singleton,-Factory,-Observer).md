# **Design Patterns (e.g., Singleton, Factory, Observer)**

## **Definition**
Design patterns are reusable solutions to common problems in software design. They represent best practices used by developers to solve recurring design challenges. Design patterns are divided into three categories:
1. **Creational Patterns**: Deal with object creation mechanisms.
2. **Structural Patterns**: Deal with object composition and relationships.
3. **Behavioral Patterns**: Deal with object interaction and responsibility.

---

## **Key Design Patterns**

### **1. Singleton Pattern (Creational)**
Ensures that a class has only one instance and provides a global point of access to it.

#### **Code Example (C++)**
```cpp
#include <iostream>
using namespace std;

class Singleton {
private:
    static Singleton* instance; // Static instance
    Singleton() {}              // Private constructor

public:
    static Singleton* getInstance() {
        if (!instance) {
            instance = new Singleton();
        }
        return instance;
    }

    void display() {
        cout << "Singleton instance!" << endl;
    }
};

// Initialize static member
Singleton* Singleton::instance = nullptr;

int main() {
    Singleton* s1 = Singleton::getInstance();
    s1->display();
    return 0;
}
