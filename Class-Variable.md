# **Class Variable**

## **Definition**
A **class variable** (also known as a static variable in some programming languages) is a variable shared by all instances of a class. Unlike instance variables that are unique to each object, class variables are associated with the class itself, not the individual objects. 

Class variables are declared with a special keyword (e.g., `static` in C++/Java) and are typically used when a value or state needs to be consistent across all instances of the class.

---

## **Key Features**
1. **Shared Across Instances**: A single copy of the variable is created and shared by all instances of the class.
2. **Access via Class Name**: Class variables can be accessed using the class name or an instance of the class.
3. **Memory Allocation**: Memory for class variables is allocated only once, at the time of class loading.
4. **Use Case**: Ideal for values such as counters, constants, or shared resources.

---

## **Code Example (C++)**

Below is an example illustrating the use of a class variable:

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string brand;
    int speed;

    // Class variable: Shared by all objects
    static int carCount;

public:
    // Constructor
    Car(string carBrand, int carSpeed) {
        brand = carBrand;
        speed = carSpeed;
        carCount++;  // Increment the class variable
    }

    // Destructor
    ~Car() {
        carCount--;  // Decrement the class variable
    }

    // Method to display car details
    void display() const {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }

    // Static method to access the class variable
    static int getCarCount() {
        return carCount;
    }
};

// Initialize the class variable
int Car::carCount = 0;

int main() {
    // Create Car objects
    Car car1("Toyota", 120);
    Car car2("Honda", 150);

    car1.display();
    car2.display();

    // Access the class variable using the class name
    cout << "Number of cars: " << Car::getCarCount() << endl;

    {
        Car car3("Ford", 140);
        cout << "Number of cars: " << Car::getCarCount() << endl;
    } // car3 goes out of scope, destructor is called

    // Final car count
    cout << "Number of cars: " << Car::getCarCount() << endl;

    return 0;
}
