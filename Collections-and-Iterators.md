# **Collections and Iterators**

## **Definition**
- **Collections**: Collections are data structures that group multiple objects into a single unit. They allow for the storage, retrieval, and manipulation of data. Common collection types include arrays, lists, sets, and maps.
- **Iterators**: An iterator is an object that enables traversal through a collection, typically one element at a time. It provides a standardized way to access elements without exposing the underlying structure.

---

## **Key Features**

### **Collections**
1. Can store multiple elements in a structured manner.
2. May allow duplicate elements (e.g., lists) or enforce uniqueness (e.g., sets).
3. Often provide methods for searching, sorting, and updating data.

### **Iterators**
1. Allow sequential access to elements in a collection.
2. Can perform operations such as traversal, filtering, and transformation.
3. Decouple iteration logic from the underlying collection.

---

## **Code Example (C++)**

Below is an example demonstrating the use of a collection (`std::vector`) and an iterator in C++:

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    // Define a collection (vector of integers)
    vector<int> numbers = {10, 20, 30, 40, 50};

    // Use an iterator to traverse the collection
    vector<int>::iterator it;

    cout << "Numbers in the collection:" << endl;
    for (it = numbers.begin(); it != numbers.end(); ++it) {
        cout << *it << " "; // Dereference the iterator to access the value
    }
    cout << endl;

    // Modify elements in the collection using the iterator
    for (it = numbers.begin(); it != numbers.end(); ++it) {
        *it *= 2; // Double each number
    }

    cout << "Modified numbers in the collection:" << endl;
    for (const int& num : numbers) { // Range-based for loop
        cout << num << " ";
    }
    cout << endl;

    return 0;
}
