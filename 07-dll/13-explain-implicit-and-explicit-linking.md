# **13. Implicit vs Explicit Linking**

Dynamic linking in Windows can be done in **two main ways**:

---

### ** Implicit Linking (Load-Time Linking)**

#### **Definition**

> Implicit linking is when the DLL is **linked to the application at compile/link time** via an **import library (.lib)**.
> The OS loader automatically loads the DLL when the program starts.

#### **Key Points**

* DLL is loaded **before `main()` executes**.
* Function addresses are resolved by the **Windows loader** using the **Import Address Table (IAT)**.
* Simpler to implement: just include the header and link with `.lib`.

#### **Example: Implicit Linking**

**DLL Header (`MyMathDLL.h`)**

```cpp
#pragma once
__declspec(dllimport) int Add(int a, int b);
```

**Application (`main.cpp`)**

```cpp
#include <iostream>
#include "MyMathDLL.h"
#pragma comment(lib, "MyMathDLL.lib")  // Link import library

int main() {
    std::cout << "Add(10,5): " << Add(10,5) << std::endl;
    return 0;
}
```

**Characteristics**

| Feature        | Details                   |
| -------------- | ------------------------- |
| DLL Load Time  | Program startup           |
| Function Call  | Direct via IAT            |
| Dependency     | DLL must exist at startup |
| Coding Effort  | Low                       |
| Error Handling | OS loader handles it      |

---

### **Explicit Linking (Run-Time Linking)**

#### **Definition**

> Explicit linking is when the DLL is **loaded manually at runtime** using `LoadLibrary()` and function addresses are retrieved with `GetProcAddress()`.

#### **Key Points**

* The DLL **may or may not be present** at startup.
* Offers **runtime flexibility**: optional modules, plugins, dynamic feature loading.
* Requires **manual error handling** for DLL load failure or missing functions.

#### **Example: Explicit Linking**

```cpp
#include <windows.h>
#include <iostream>

typedef int (*AddFunc)(int, int);

int main() {
    HMODULE hDLL = LoadLibrary(L"MyMathDLL.dll");
    if (!hDLL) {
        std::cout << "DLL not found!\n";
        return 1;
    }

    AddFunc Add = (AddFunc)GetProcAddress(hDLL, "Add");
    if (!Add) {
        std::cout << "Function not found!\n";
        FreeLibrary(hDLL);
        return 1;
    }

    std::cout << "Add(10,5): " << Add(10,5) << std::endl;
    FreeLibrary(hDLL); // Unload DLL
    return 0;
}
```

**Characteristics**

| Feature       | Details                          |
| ------------- | -------------------------------- |
| DLL Load Time | Runtime (manual)                 |
| Function Call | Through function pointer         |
| Dependency    | DLL may or may not exist         |
| Coding Effort | High (error handling required)   |
| Flexibility   | High (plugins, optional modules) |

---

### **Comparison Table: Implicit vs Explicit Linking**

| Feature        | Implicit Linking            | Explicit Linking                            |
| -------------- | --------------------------- | ------------------------------------------- |
| Load Time      | Load-time                   | Runtime                                     |
| DLL Dependency | Must exist                  | Optional                                    |
| Coding Effort  | Easy                        | Moderate/High                               |
| Function Call  | Direct via IAT              | Function pointer                            |
| Error Handling | Automatic by loader         | Manual (`LoadLibrary` + `GetProcAddress`)   |
| Use Case       | Mandatory DLLs, system APIs | Optional features, plugins, runtime modules |

---

### **Real-World Examples**

* **Implicit Linking**:
  Windows API usage (`kernel32.dll`, `user32.dll`) — every EXE relies on these DLLs at startup.
* **Explicit Linking**:
  Plugin systems like Photoshop filters, media player codecs, or optional modules in large applications — loaded only if needed.

---

> “When should you use explicit linking over implicit linking?”

Answer:

> “Use explicit linking when the DLL is optional, or you want runtime flexibility, plugin support, or delayed loading. Implicit linking is better for DLLs that are mandatory and always required by the program.”

