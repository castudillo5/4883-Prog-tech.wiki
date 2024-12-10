# **File I/O in OOP**

## **Definition**
**File Input/Output (File I/O)** in Object-Oriented Programming (OOP) refers to reading from and writing to files using classes and objects. File I/O allows programs to persist data by storing it in files and retrieving it when needed. This is achieved using file streams provided by libraries, such as `<fstream>` in C++.

---

## **Key Classes in C++ File I/O**
1. **`ifstream`**: Used for reading from files (input stream).
2. **`ofstream`**: Used for writing to files (output stream).
3. **`fstream`**: Used for both reading and writing to files.

---

## **Code Example (C++)**

Here’s an example of reading from and writing to files using File I/O in C++:

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class FileManager {
private:
    string fileName;

public:
    // Constructor
    FileManager(string fName) : fileName(fName) {}

    // Write data to file
    void writeToFile(const string& data) {
        ofstream outFile(fileName, ios::app); // Open file in append mode
        if (outFile.is_open()) {
            outFile << data << endl;
            cout << "Data written to file: " << fileName << endl;
        } else {
            cout << "Failed to open file for writing." << endl;
        }
        outFile.close();
    }

    // Read data from file
    void readFromFile() {
        ifstream inFile(fileName);
        if (inFile.is_open()) {
            string line;
            cout << "Reading from file: " << fileName << endl;
            while (getline(inFile, line)) {
                cout << line << endl;
            }
        } else {
            cout << "Failed to open file for reading." << endl;
        }
        inFile.close();
    }
};

int main() {
    FileManager fileManager("example.txt");

    // Write data to file
    fileManager.writeToFile("Hello, World!");
    fileManager.writeToFile("This is a test file.");

    // Read data from file
    fileManager.readFromFile();

    return 0;
}
