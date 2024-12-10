# **Object Relationships (Association, Aggregation, Composition)**

## **Definition**
In Object-Oriented Programming (OOP), **object relationships** refer to how objects of different classes interact with one another. These relationships define how objects are connected and how they share or manage resources.

The three main types of object relationships are:
1. **Association**
2. **Aggregation**
3. **Composition**

Each type represents a different level of dependency between objects.

---

## **Key Points**
### **Association**
- **Association** is the simplest relationship between objects, where one object is associated with another, but they are independent of each other.
- Objects involved in association can exist independently.
- Example: A `Student` and a `Course`. A student may be enrolled in multiple courses, but neither is dependent on the other’s existence.

### **Aggregation**
- **Aggregation** is a special form of association where one object (the whole) contains other objects (the parts), but the parts can exist independently of the whole.
- The whole object does not manage the lifecycle of the parts.
- Example: A `Library` contains `Books`. Books can exist independently of a library, and a library can have multiple books.

### **Composition**
- **Composition** is a stronger form of aggregation where one object (the whole) contains other objects (the parts), and the parts cannot exist independently of the whole.
- If the whole object is destroyed, the contained objects are also destroyed.
- Example: A `House` contains `Rooms`. If the house is destroyed, the rooms no longer exist.

---

## **Code Example (C++)**

Here’s an example illustrating Association, Aggregation, and Composition in C++:

```cpp
#include <iostream>
#include <vector>
using namespace std;

// Association Example: Student and Course
class Course {
public:
    void display() {
        cout << "Course: Mathematics" << endl;
    }
};

class Student {
public:
    void enrollInCourse(Course &course) {
        cout << "Student enrolled in course." << endl;
        course.display();
    }
};

// Aggregation Example: Library and Books
class Book {
public:
    void display() {
        cout << "Book: C++ Programming" << endl;
    }
};

class Library {
private:
    vector<Book> books;
public:
    void addBook(Book &book) {
        books.push_back(book);
        cout << "Book added to library." << endl;
    }
};

// Composition Example: House and Rooms
class Room {
public:
    void display() {
        cout << "Room: Bedroom" << endl;
    }
};

class House {
private:
    Room room;
public:
    void display() {
        cout << "House with a ";
        room.display();
    }
};

int main() {
    // Association: Student and Course
    Course course;
    Student student;
    student.enrollInCourse(course);

    // Aggregation: Library and Books
    Book book;
    Library library;
    library.addBook(book);

    // Composition: House and Rooms
    House house;
    house.display();

    return 0;
}
