# **14. Types of Explicit Linking**

Explicit linking (or **run-time linking**) means the DLL is **loaded manually during program execution**, rather than at load time. Within explicit linking, there are **two main approaches**:

---

### ** Standard Explicit Linking (Using `LoadLibrary` / `GetProcAddress`)**

#### **Definition**

* The application manually loads a DLL using `LoadLibrary()`.
* Function addresses are retrieved using `GetProcAddress()`.
* The DLL is **unloaded using `FreeLibrary()`** when no longer needed.

#### **How It Works**

1. Call `LoadLibrary("DLLName.dll")` → returns `HMODULE`.
2. Call `GetProcAddress(hModule, "FunctionName")` → returns a function pointer.
3. Use the function pointer to call the DLL function.
4. When done, call `FreeLibrary(hModule)` to release it.

#### **Example**

```cpp
#include <windows.h>
#include <iostream>

typedef int(*AddFunc)(int, int);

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

    FreeLibrary(hDLL);
    return 0;
}
```

**Characteristics**

* DLL is loaded **only when needed**.
* Function calls go through **function pointers**.
* Error handling is required for missing DLLs or functions.
* Allows **optional features, plugin systems, and runtime flexibility**.

---

### ** Delayed Loading (Linker-Supported Explicit Linking)**

#### **Definition**

* Introduced in **Visual C++** as a compiler/linker feature.
* Allows the executable to **reference DLL functions as if implicit**, but the DLL is loaded **only when the function is actually called**.
* Uses the `/DELAYLOAD` linker option.

#### **How It Works**

1. Declare `__declspec(dllimport)` as usual.
2. Link with `/DELAYLOAD:MyMathDLL.dll`.
3. The first call to a function triggers the DLL load automatically.
4. The system handles function pointer resolution behind the scenes.

#### **Example**

```cpp
#include <iostream>
#include "MyMathDLL.h"
#pragma comment(lib, "MyMathDLL.lib")
#pragma comment(linker, "/DELAYLOAD:MyMathDLL.dll")

int main() {
    // DLL will load here only when Add() is called for the first time
    std::cout << "Add(10,5): " << Add(10,5) << std::endl;
    return 0;
}
```

**Characteristics**

* Similar to **implicit linking** in syntax (no `LoadLibrary` in code).
* DLL **loads on first function call**, not at startup.
* Error handling can be done via **`__delayLoadHelper` hooks**.
* Useful for **large DLLs or optional features** without manually writing `LoadLibrary`.

---

### ** Comparison of Explicit Linking Types**

| Feature        | Standard Explicit Linking                    | Delayed Loading                                |
| -------------- | -------------------------------------------- | ---------------------------------------------- |
| Syntax         | `LoadLibrary + GetProcAddress`               | Normal function call (`__declspec(dllimport)`) |
| DLL Load Time  | When `LoadLibrary` is called                 | First call to DLL function                     |
| Coding Effort  | High                                         | Low                                            |
| Flexibility    | High                                         | Medium                                         |
| Error Handling | Manual                                       | Can use hooks                                  |
| Use Case       | Plugins, optional modules, runtime decisions | Optional system libraries, large DLLs          |

---

### ** Key Interview Points**

1. Standard explicit linking = full control, manual load/unload.
2. Delayed loading = compiler/linker handles runtime load automatically.
3. Both are types of explicit linking because the DLL is **not loaded at program startup**.
4. **Difference from implicit linking**:

   * Implicit = loaded at startup.
   * Explicit = loaded at runtime, either manually or delayed.

---

> “Can you call a DLL function without linking at compile time?”

Answer:

> “Yes, either via **explicit linking using `LoadLibrary` and `GetProcAddress`**, or using **delayed loading**, where the linker generates code to load the DLL on first call.”

