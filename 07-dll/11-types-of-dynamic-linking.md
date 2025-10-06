# **11. Types of Dynamic Linking**

Dynamic linking in Windows (and generally in modern OSes) can be classified based on **when the DLL is loaded** and **how it is used** by the application.

---

### ** Implicit Linking (Load-time Dynamic Linking)**

#### **Definition**

* The DLL is **linked at compile/link time** through an **import library (`.lib`)**.
* The operating system **loads the DLL automatically** when the application starts.
* All function addresses are **resolved by the loader** before `main()` begins.

#### **How It Works**

1. Developer marks functions with `__declspec(dllimport)`.
2. The project links with the **import library (`.lib`)** provided by the DLL.
3. The **Windows Loader** loads the DLL at program start.
4. The Import Address Table (IAT) is updated with actual function addresses.

#### **Example**

```cpp
// MyMathDLL.h
#pragma once
__declspec(dllimport) int Add(int a, int b);

// main.cpp
#include <iostream>
#include "MyMathDLL.h"
#pragma comment(lib, "MyMathDLL.lib")  // Link import library

int main() {
    std::cout << "Add(10,5): " << Add(10,5);
    return 0;
}
```

**Characteristics**

* DLL **must be present** when the program starts.
* Simpler coding — no `LoadLibrary()` or `GetProcAddress()`.
* Slightly faster function calls (direct through IAT).

**Use Case**

* Most Windows API calls (e.g., `kernel32.dll`, `user32.dll`) are implicitly linked.

---

### ** Explicit Linking (Run-time Dynamic Linking)**

#### **Definition**

* The DLL is **loaded manually at runtime** using `LoadLibrary()`.
* Function addresses are obtained using `GetProcAddress()`.
* Provides **flexibility** — can choose whether to load a DLL at runtime.

#### **How It Works**

1. The program **does not depend on the DLL at load time**.
2. Calls `LoadLibrary("MyDLL.dll")` to load it into memory.
3. Uses `GetProcAddress("FunctionName")` to get function pointers.
4. Calls the function via pointer.
5. Optional: unload the DLL using `FreeLibrary()`.

#### **Example**

```cpp
#include <windows.h>
#include <iostream>

typedef int (*AddFunc)(int, int);

int main() {
    HMODULE hLib = LoadLibrary(L"MyMathDLL.dll");
    if (!hLib) {
        std::cout << "DLL not found\n";
        return 1;
    }

    AddFunc Add = (AddFunc)GetProcAddress(hLib, "Add");
    if (!Add) {
        std::cout << "Function not found\n";
        FreeLibrary(hLib);
        return 1;
    }

    std::cout << "Add(10,5): " << Add(10,5) << std::endl;

    FreeLibrary(hLib);  // unload DLL
    return 0;
}
```

**Characteristics**

* DLL **may or may not be present** at startup.
* Enables **plugin systems**, optional modules, or late binding.
* Slightly more coding effort (need to check for errors).
* Function calls go through **function pointers**, which adds a small overhead.

**Use Case**

* Plugins in software (e.g., Photoshop filters, media player codecs).
* Optional feature modules in large applications.

---

### **Mixed Linking (Rare / Advanced)**

* Some applications combine **implicit and explicit linking**.
* Core DLLs are implicitly linked, optional modules loaded explicitly.
* Example: A game engine may load its rendering DLL implicitly, and optional physics or AI plugins explicitly.

---

### **Comparison Table**

| Feature        | Implicit Linking        | Explicit Linking                 |
| -------------- | ----------------------- | -------------------------------- |
| DLL Load Time  | Load-time               | Runtime                          |
| Function Calls | Direct via IAT          | Via function pointer             |
| Dependency     | DLL must exist at start | DLL may or may not exist         |
| Flexibility    | Low                     | High (plugins, optional modules) |
| Coding Effort  | Low                     | High                             |
| Error Handling | Automatic by loader     | Manual (check for null handles)  |
| Performance    | Slightly faster         | Slightly slower                  |

---

### **Key Points for Interviews**

1. **Implicit linking** → simpler, for mandatory DLLs.
2. **Explicit linking** → flexible, for optional features, plugins, runtime decisions.
3. Windows loader handles **IAT resolution** for implicit linking.
4. **LoadLibrary() + GetProcAddress()** = explicit linking.

