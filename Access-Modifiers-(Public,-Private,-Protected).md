# Access Modifiers (Public, Private, Protected)

## Definition
**Access Modifiers** in Object-Oriented Programming control the visibility and accessibility of class members (attributes and methods). They are used to enforce encapsulation and protect the integrity of an object's data.

---

## Types of Access Modifiers
| Modifier   | Visibility Scope                                                                                     |
|------------|-----------------------------------------------------------------------------------------------------|
| **Public** | Members are accessible from **anywhere**, including outside the class.                              |
| **Private**| Members are accessible **only within the same class** and are hidden from derived classes or outside.|
| **Protected** | Members are accessible **within the same class and derived classes**, but not from outside the hierarchy.|

---

## Code Example (C++)
Below is a C++ example demonstrating how `public`, `private`, and `protected` access modifiers work:

```cpp
#include <iostream>
using namespace std;

class Person {
private:
    string name;  // Private: only accessible within the class

protected:
    int age;  // Protected: accessible within the class and derived classes

public:
    // Public: accessible from anywhere
    void setName(string personName) {
        name = personName;
    }

    string getName() {
        return name;
    }

    void setAge(int personAge) {
        age = personAge;
    }

    int getAge() {
        return age;
    }
};

// Derived class
class Student : public Person {
public:
    void introduce() {
        cout << "Hi, I am " << getName() << " and I am " << age << " years old." << endl;
    }
};

int main() {
    Student student;
    student.setName("Alice");  // Public: accessible
    student.setAge(20);        // Public: accessible

    student.introduce();  // Accesses protected member `age` via derived class

    // Uncommenting the following lines will cause errors:
    // student.name = "Bob";  // Error: `name` is private
    // student.age = 21;      // Error: `age` is protected

    return 0;
}
