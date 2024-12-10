# **Testing in OOP (Unit Testing, Test-Driven Development)**

## **Definition**
Testing in Object-Oriented Programming (OOP) is a critical process to ensure that the software behaves as expected and that bugs are identified and fixed early. The most common types of testing in OOP are **Unit Testing** and **Test-Driven Development (TDD)**. Both practices are aimed at improving the quality, reliability, and maintainability of the code.

---

## **1. Unit Testing**

### **Definition**
**Unit Testing** is a type of software testing where individual units or components of a program (typically functions or methods) are tested in isolation. The goal is to validate that each unit performs as expected.

### **Key Points**:
- **Isolated Testing**: Each unit is tested independently from the rest of the application.
- **Automated Tests**: Unit tests are often automated, making it easier to run them frequently during development.
- **Test Coverage**: A set of unit tests can cover various scenarios, ensuring that edge cases and expected behaviors are verified.

### **Unit Testing Process**:
1. Write tests for each method or function in isolation.
2. Execute the tests to verify that each unit behaves as expected.
3. Refactor the code (if needed) to improve its functionality without breaking the tests.

### **Unit Testing Example (C++)**

Using a testing framework like **Google Test**, a basic unit test could look like this:

```cpp
#include <iostream>
#include <gtest/gtest.h>
using namespace std;

class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }
    int subtract(int a, int b) {
        return a - b;
    }
};

// Unit Test for Calculator class
TEST(CalculatorTest, AddFunction) {
    Calculator calc;
    EXPECT_EQ(calc.add(3, 5), 8);  // Test addition
    EXPECT_EQ(calc.add(-1, 1), 0); // Test with negative numbers
}

TEST(CalculatorTest, SubtractFunction) {
    Calculator calc;
    EXPECT_EQ(calc.subtract(5, 3), 2); // Test subtraction
    EXPECT_EQ(calc.subtract(5, 10), -5); // Test when result is negative
}

int main(int argc, char** argv) {
    ::testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
