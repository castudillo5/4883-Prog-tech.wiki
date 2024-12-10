# **Exception Handling**

## **Definition**
**Exception Handling** is a mechanism in programming used to manage runtime errors or unexpected events, ensuring that the program can continue its execution or terminate gracefully. It involves the use of constructs such as `try`, `catch`, `throw`, and `finally` to handle errors and exceptions in a structured way.

---

## **Key Features**
1. **Detection**: Identify errors or exceptions during program execution.
2. **Handling**: Provide mechanisms to recover or gracefully exit.
3. **Separation of Concerns**: Keep error-handling code separate from regular logic.

---

## **Keywords in C++**
- **`try`**: Defines a block of code to test for exceptions.
- **`throw`**: Throws an exception when an error occurs.
- **`catch`**: Defines a block of code to handle the thrown exception.

---

## **Code Example (C++)**

Here’s an example demonstrating exception handling in C++:

```cpp
#include <iostream>
using namespace std;

double divide(double numerator, double denominator) {
    if (denominator == 0) {
        throw invalid_argument("Division by zero is not allowed.");
    }
    return numerator / denominator;
}

int main() {
    double num, denom;

    cout << "Enter numerator: ";
    cin >> num;
    cout << "Enter denominator: ";
    cin >> denom;

    try {
        double result = divide(num, denom);
        cout << "Result: " << result << endl;
    } catch (const invalid_argument& e) {
        cout << "Error: " << e.what() << endl;
    }

    cout << "Program continues..." << endl;
    return 0;
}
