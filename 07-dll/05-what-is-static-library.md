# **5. What is Static Library?**

A **Static Library** is a collection of precompiled object files (`.obj` files) that are **linked into a program at compile time** (specifically during the linking phase).

Once linked, the library’s machine code becomes a **part of the final executable (.exe)** — hence the term *“static”*.
This means all the required functions from the library are **copied into the binary** during build time.

---

### **File Extensions**

* On **Windows** → `.lib`
* On **Linux / macOS** → `.a`

---

### **Key Characteristics**

| Property         | Description                                                                            |
| ---------------- | -------------------------------------------------------------------------------------- |
| **Linking Time** | Happens **before** the program runs (compile/link time).                               |
| **Dependency**   | No need to have the `.lib` file during runtime; all code is already inside the `.exe`. |
| **Size**         | The final executable is **larger** because it includes all linked library code.        |
| **Performance**  | Slightly **faster** at runtime — no dynamic loading required.                          |
| **Updates**      | If you change the library, you must **rebuild** the executable.                        |
| **Portability**  | Easier to distribute — only `.exe` file is needed.                                     |

---

### **Structure of a Static Library**

A static library is basically an **archive** of `.obj` (compiled object) files.

For example:

```
math.obj
string_utils.obj
file_io.obj
```

→ combined into one file:

```
mylib.lib
```

---

## **Example**

Let’s create and use a static library in **C++ (Win32 / Visual Studio)**.

---

### **Step 1: Create the Static Library Project**

####  Project: `MyMathLib`

**File: MyMathLib.h**

```cpp
// MyMathLib.h
#pragma once

int Add(int a, int b);
int Subtract(int a, int b);
```

**File: MyMathLib.cpp**

```cpp
// MyMathLib.cpp
#include "MyMathLib.h"

int Add(int a, int b) {
    return a + b;
}

int Subtract(int a, int b) {
    return a - b;
}
```

 Build this project as **Static Library (.lib)**
The compiler generates:

```
MyMathLib.lib
MyMathLib.obj
```

---

### **Step 2: Create an Application That Uses the Library**

#### Project: `MathApp`

**File: main.cpp**

```cpp
#include <iostream>
#include "MyMathLib.h"
#pragma comment(lib, "MyMathLib.lib")  // Link library manually

int main() {
    int a = 10, b = 5;
    std::cout << "Add: " << Add(a, b) << std::endl;
    std::cout << "Subtract: " << Subtract(a, b) << std::endl;
    return 0;
}
```

---

### **Step 3: Build the Application**

1. Place `MyMathLib.lib` in the **same folder** or add its path in:

   ```
   Project Properties → Linker → Additional Library Directories
   ```
2. Add `MyMathLib.h` path in:

   ```
   C/C++ → General → Additional Include Directories
   ```
3. Build the project.

 The linker will copy the necessary object code from `MyMathLib.lib` into your `.exe`.

---

### **Step 4: Output**

```
Add: 15
Subtract: 5
```

---

### **Diagram (Conceptual)**

```
+-----------------+       +-----------------+       +-----------------------+
|  MyMathLib.cpp  | --->  |  MyMathLib.obj  | --->  |  MyMathLib.lib (archive) |
+-----------------+       +-----------------+       +-----------------------+

Then:

+-----------------+      +-----------------------+       +----------------------+
|  main.cpp       | ---> |  MathApp.obj          | --->  |  MathApp.exe         |
|                 |      |  + MyMathLib.lib code |       |  (Contains library)  |
+-----------------+      +-----------------------+       +----------------------+
```

---

### **Advantages of Static Libraries**

Fast execution — no runtime dependency.
Easier deployment — single `.exe`.
Simplifies versioning — no DLL hell.
No risk of missing library files at runtime.

---

### **Disadvantages**

Larger `.exe` size.
Requires rebuild if library code changes.
Can’t share library between multiple processes (in memory).
