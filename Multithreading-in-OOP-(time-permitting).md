# **Multithreading in OOP (time permitting)**

## **Definition**
**Multithreading** in Object-Oriented Programming (OOP) refers to the concurrent execution of multiple threads within a program. A thread is the smallest unit of a CPU's execution. In multithreading, a program can perform multiple tasks simultaneously, which improves performance and responsiveness, particularly in tasks that can run independently.

In OOP, multithreading can be used to enhance the performance of applications by performing operations like data processing, file I/O, or network communication in parallel.

---

## **Key Points**
1. **Concurrency**: Multithreading allows tasks to run concurrently, meaning they can be executed at the same time, or they can be executed in overlapping time periods.
2. **Thread Creation**: Threads are created by extending the `Thread` class or implementing the `Runnable` interface (in Java) or using the `std::thread` class in C++.
3. **Synchronization**: When multiple threads access shared resources, synchronization is necessary to avoid data corruption. Techniques like locks and mutexes are used for this.
4. **Deadlock**: A situation where two or more threads are blocked forever, each waiting for the other to release a resource.

---

## **Code Example (C++)**

Here’s a simple example demonstrating multithreading in C++ using the `std::thread` library:

```cpp
#include <iostream>
#include <thread>
using namespace std;

// Function to be executed in a thread
void printHello() {
    cout << "Hello from thread!" << endl;
}

// Function to be executed in another thread
void printGoodbye() {
    cout << "Goodbye from thread!" << endl;
}

int main() {
    // Create two threads
    thread t1(printHello);
    thread t2(printGoodbye);

    // Wait for both threads to finish
    t1.join();
    t2.join();

    return 0;
}
