# **Operator Overloading**

## **Definition**
**Operator overloading** in Object-Oriented Programming (OOP) allows custom behavior to be defined for operators (e.g., `+`, `-`, `*`, etc.) when they are applied to user-defined types (classes). By overloading operators, you can make objects of your class work with standard operators, improving the readability and usability of your code.

For example, you can define what it means to "add" two `ComplexNumber` objects using the `+` operator, or how to compare two `Date` objects using the `==` operator.

---

## **Key Points**
1. **Custom Behavior**: Operator overloading lets you define how operators behave when used with objects of a class.
2. **Improves Readability**: By overloading operators, you can make expressions involving objects more intuitive.
3. **Overloadable Operators**: Not all operators can be overloaded. For instance, `::`, `sizeof`, `.*`, and `?:` cannot be overloaded.
4. **Syntax**: Operator overloading is done using the `operator` keyword followed by the operator you want to overload.
5. **Member vs Non-Member Functions**: Operator overloading can be done either as a member function or a non-member function (friend function).
6. **Maintainability**: Overloading operators should be done cautiously, as it can sometimes lead to confusing or unexpected behavior if not implemented clearly.

---

## **Code Example (C++)**

Here’s an example demonstrating operator overloading in C++ with a `ComplexNumber` class that overloads the `+` operator:

```cpp
#include <iostream>
using namespace std;

class ComplexNumber {
private:
    double real;
    double imaginary;
public:
    // Constructor
    ComplexNumber(double r, double i) : real(r), imaginary(i) {}

    // Overloading the + operator to add two ComplexNumber objects
    ComplexNumber operator+(const ComplexNumber &other) {
        return ComplexNumber(real + other.real, imaginary + other.imaginary);
    }

    // Function to display the complex number
    void display() {
        cout << real << " + " << imaginary << "i" << endl;
    }
};

int main() {
    ComplexNumber num1(2.5, 3.5);
    ComplexNumber num2(1.5, 4.5);

    ComplexNumber result = num1 + num2; // Using overloaded + operator
    result.display();

    return 0;
}
