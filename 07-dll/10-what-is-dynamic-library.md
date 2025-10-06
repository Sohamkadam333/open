# **10. What is a Dynamic Library?**

A **Dynamic Library** (also called **Dynamic Link Library or DLL**) is a **compiled library of functions and resources** that is **loaded by an application at runtime**.

Unlike static libraries:

* The code is **not merged into the executable**.
* The library can be **shared among multiple processes**.
* It allows for **modular, reusable, and updatable code**.

---

### **File Extensions**

| OS           | Extension | Example                      |
| ------------ | --------- | ---------------------------- |
| Windows      | `.dll`    | `kernel32.dll`, `user32.dll` |
| Linux / Unix | `.so`     | `libm.so`, `libpthread.so`   |
| macOS        | `.dylib`  | `libSystem.dylib`            |

---

### **Characteristics of DLLs**

1. Contains **functions**, **classes**, and **resources** like icons, bitmaps, dialogs.
2. Can be loaded **implicitly** (load-time) or **explicitly** (run-time).
3. Supports **versioning** — multiple applications can share the same DLL.
4. Reduces **executable size** and memory usage.

---

## **How a Dynamic Library Works**

Dynamic libraries work by **deferring linking to runtime**, unlike static libraries where linking happens at compile time.

### **Step 1: Compilation**

* You create a DLL project.
* Functions intended for external use are marked with `__declspec(dllexport)`.

```cpp
// MyMathDLL.h
#pragma once

#ifdef MYMATH_EXPORTS
#define MYMATH_API __declspec(dllexport)
#else
#define MYMATH_API __declspec(dllimport)
#endif

extern "C" MYMATH_API int Add(int a, int b);
```

```cpp
// MyMathDLL.cpp
#include "MyMathDLL.h"

int Add(int a, int b) {
    return a + b;
}
```

* Compile the project → generates:

  * `MyMathDLL.dll` → dynamic library
  * `MyMathDLL.lib` → import library (used for implicit linking)

---

### **Step 2: Linking**

#### **Implicit Linking (Load-time)**

* The application links to the **import library (.lib)**.
* During program start, **Windows loader loads the DLL**.
* The executable’s **Import Address Table (IAT)** is updated with actual function addresses from the DLL.

```cpp
// main.cpp
#include <iostream>
#include "MyMathDLL.h"
#pragma comment(lib, "MyMathDLL.lib")

int main() {
    std::cout << "Add(10, 5): " << Add(10, 5) << std::endl;
    return 0;
}
```

---

#### **Explicit Linking (Run-time)**

* The program manually loads the DLL using `LoadLibrary()`.
* Retrieves function addresses using `GetProcAddress()`.
* Allows **dynamic module loading**, optional features, or plugins.

```cpp
#include <windows.h>
#include <iostream>

typedef int(*AddFunc)(int, int);

int main() {
    HMODULE hLib = LoadLibrary(L"MyMathDLL.dll");
    if (!hLib) return 1;

    AddFunc Add = (AddFunc)GetProcAddress(hLib, "Add");
    if (!Add) return 1;

    std::cout << "Add(10,5): " << Add(10,5) << std::endl;
    FreeLibrary(hLib);
}
```

---

### **Step 3: Loading & Memory Mapping**

When a DLL is loaded:

1. Windows **maps the DLL into memory**.
2. Fixes all **relocations** for the base address.
3. Updates the **IAT** (Import Address Table) for all imported symbols.
4. Multiple processes can share the same DLL code pages in memory.

**Memory Layout Example:**

```
Process Memory:
+---------------------+
| Code & Data of EXE  |
+---------------------+
| DLL mapped here     | <- Shared code pages
+---------------------+
| Stack               |
| Heap                |
+---------------------+
```

---

### **Step 4: Execution**

* Calls to DLL functions are routed through the **IAT**.
* DLL code runs in the context of the calling process.
* When done, `FreeLibrary()` can unload it (if explicitly loaded).

---

### **Advantages of DLLs**

 Smaller executables.
 Code sharing across processes.
 Easy updates without rebuilding dependent apps.
 Supports runtime modularity and plugins.
 Reduces memory usage.

---

### **Disadvantages**

 Dependent on DLLs being present at runtime.
 Startup slightly slower due to runtime binding.
 Risk of version mismatch (DLL Hell).
 Security risk if DLLs are replaced or tampered.

---

### **Real Windows Examples**

* `kernel32.dll` → Core system functions (process, memory, file I/O)
* `user32.dll` → GUI operations
* `gdi32.dll` → Graphics
* `ws2_32.dll` → Networking functions
* `msvcrt.dll` → C runtime shared by multiple programs

---

### **Summary Diagram: Dynamic Library Workflow**

```
Build Time:
+-------------------+      +---------------------+
| main.cpp          | ---> | main.obj            |
+-------------------+      +---------------------+
         |
         v
  Link with import lib (.lib)
         |
         v
+----------------------------+
| main.exe                  |
| - Import Table (DLL name) |
+----------------------------+

Run Time:
+--------------------------+
| main.exe                 |
| IAT -> Add() -> MyMath.dll in memory
+--------------------------+
```

---


> “What is a DLL and how does it work?”

Answer concisely:

> “A DLL is a dynamic library that contains functions and resources shared at runtime. It allows multiple applications to use the same code in memory, reducing executable size and enabling modularity. The OS loader maps the DLL into memory, resolves function addresses via the Import Address Table, and then the application can call the DLL functions either implicitly or explicitly.”

