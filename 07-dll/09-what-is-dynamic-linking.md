# **9. What is Dynamic Linking?**

> **Dynamic Linking** is the process of linking a program with a library **at runtime** (when the program is loaded into memory or during execution), instead of linking it **at compile time**.

In dynamic linking, **the library code is not copied** into the executable.
Instead, the executable just contains **references (import addresses)** to external functions that are **resolved when the program runs**.

---

### **File Extensions**

| OS           | File Extension                | Example                      |
| ------------ | ----------------------------- | ---------------------------- |
| Windows      | `.dll` (Dynamic Link Library) | `user32.dll`, `kernel32.dll` |
| Linux / Unix | `.so` (Shared Object)         | `libm.so`, `libpthread.so`   |
| macOS        | `.dylib`                      | `libSystem.dylib`            |

---

## **Types of Dynamic Linking**

| Type                             | Description                                                                                       | Example                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Implicit (Load-time) Linking** | DLLs are loaded automatically by Windows **when the program starts**.                             | You include `.lib` in project or use `__declspec(dllimport)` |
| **Explicit (Run-time) Linking**  | DLLs are loaded manually using `LoadLibrary()` and `GetProcAddress()` **while the program runs**. | Plugin systems, dynamic feature loading                      |

---

## **How Dynamic Linking Works (Under the Hood)**

### **Compilation Phase**

When you compile your source code that calls a DLL function, the compiler:

* Doesn’t include the actual function body.
* Only marks it as an **external reference** (`__declspec(dllimport)`).
* Generates an **Import Library (.lib)** that contains the function stubs and import table.

Example:

```cpp
// main.cpp
#include "MyMath.h"
int main() { return Add(5, 3); }
```

The compiler doesn’t know where `Add()` is defined — just that it will be imported from a DLL.

---

###  **Linking Phase**

During linking:

* The linker links against the **import library (.lib)**, not the DLL itself.
* It embeds an **Import Address Table (IAT)** into the `.exe`.

The `.exe` now contains:

* The names of DLLs it depends on (e.g., `MyMath.dll`)
* The list of functions imported (e.g., `Add`, `Subtract`)

---

### **Program Load Time**

When the `.exe` is started:

* The **Windows Loader** checks the Import Table.
* For each DLL listed, it:

  * Loads the DLL into memory (if not already loaded).
  * Finds the addresses of required functions.
  * Updates the **IAT (Import Address Table)** with the actual addresses.

After this, the program’s function calls directly jump to the DLL function addresses.

---

###  **Runtime Execution**

When your code calls:

```cpp
Add(5, 3);
```

…it’s actually calling through a function pointer stored in the Import Address Table (IAT).

This indirection allows:

* DLLs to be shared among multiple processes.
* Code to be patched or updated independently.

---

## **Diagram: Dynamic Linking Workflow**

```
Build Time:
+--------------+      +--------------+
|  main.cpp    | ---> |  main.obj    |
+--------------+      +--------------+
         |
         v
  Links with import lib (.lib)
         |
         v
+---------------------------------------+
|  main.exe                            |
|  - Import Table (MyMath.dll, Add)     |
+---------------------------------------+

Run Time:
+---------------------------------------+
|  main.exe                            |
|  IAT → Add() → [MyMath.dll in memory]|
+---------------------------------------+
           ↑
           | Loaded by Windows Loader
           |
+-------------------+
| MyMath.dll        |
| Add(), Subtract() |
+-------------------+
```

---

## **Example 1: Implicit Dynamic Linking**

### `MyMath.h`

```cpp
#pragma once
__declspec(dllimport) int Add(int a, int b);
```

### `main.cpp`

```cpp
#include <iostream>
#include "MyMath.h"

#pragma comment(lib, "MyMath.lib") // import library, not the DLL itself

int main() {
    std::cout << "Add(10,5): " << Add(10, 5) << std::endl;
    return 0;
}
```

When built:

* The `.exe` depends on `MyMath.dll`.
* The function address is resolved at load time.

---

## **Example 2: Explicit Dynamic Linking**

When you want **full control** (load DLL at runtime manually).

```cpp
#include <windows.h>
#include <iostream>

typedef int (*AddFunc)(int, int);

int main() {
    HMODULE hLib = LoadLibrary(L"MyMath.dll");
    if (!hLib) {
        std::cout << "Failed to load MyMath.dll\n";
        return 1;
    }

    AddFunc Add = (AddFunc)GetProcAddress(hLib, "Add");
    if (!Add) {
        std::cout << "Failed to find Add function\n";
        FreeLibrary(hLib);
        return 1;
    }

    std::cout << "Add(10,5): " << Add(10, 5) << std::endl;
    FreeLibrary(hLib);
    return 0;
}
```

 Here, `LoadLibrary()` loads the DLL at runtime.
 `GetProcAddress()` gives you the address of the function.
 Useful for **plugins**, **optional features**, or **runtime dependency resolution**.

---

## **Advantages of Dynamic Linking**

Smaller executable size.
 Less memory use (shared among processes).
 Easy to patch/update.
 Modular and flexible design.
 Enables plugins and late binding.

---

## **Disadvantages**

 Slower load/startup time (because of runtime binding).
 DLL version conflicts (“DLL Hell”).
 Dependency on external files — missing DLL causes runtime error.
 Slightly more complex debugging.
 Risk of DLL injection or tampering (in insecure environments).

---

## **Windows System Example**

Every Windows application uses DLLs such as:

* `kernel32.dll` → process, file, memory management
* `user32.dll` → UI and window handling
* `gdi32.dll` → graphics
* `advapi32.dll` → registry and security
* `ws2_32.dll` → networking

If these were statically linked, every `.exe` would be **hundreds of MBs**.

---

## ** Interview Tip**

If asked:

> “Explain what happens when a dynamically linked application starts.”

Say this:

> “When an EXE starts, the Windows Loader inspects its Import Table, loads all required DLLs into memory, resolves each imported symbol by finding its actual address in the DLL, and writes that address into the Import Address Table. After that, function calls go directly through these resolved pointers.”

---

## **In Short**

| Static Linking                 | Dynamic Linking           |
| ------------------------------ | ------------------------- |
| Library merged at compile time | Library loaded at runtime |
| No external dependency         | External DLL required     |
| Large EXE                      | Smaller EXE               |
| Fast load                      | Slight delay on startup   |
| Rebuild to update              | Replace DLL to update     |

