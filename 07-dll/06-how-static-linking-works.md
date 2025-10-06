# **6. How Static Linking Works**

**Static linking** is the process by which the **linker copies all required functions and data** from static libraries (`.lib` files) and **merges them into the final executable (`.exe` or `.dll`)** at **build time**.

So instead of loading the library at runtime (like a DLL), the linker **bakes** the code right into your `.exe`.

---

## **Step-by-Step Working**

Let’s walk through the internal process.

---

###  **1. Compilation Phase**

Each source file (`.cpp`) is **compiled separately** by the compiler (`cl.exe` in Visual Studio).

Example:

```
main.cpp → main.obj
math.cpp → math.obj
```

At this stage:

* Each `.obj` contains **machine code** and **symbol tables** (function names, variables, etc.).
* No actual linking yet — unresolved references are marked as *extern*.

Example:

```cpp
// main.cpp
#include "math.h"

int main() {
    int r = Add(3, 2); // "Add" is unresolved here
    return 0;
}
```

→ The compiler says:
❗ *“Symbol Add is external, will be resolved by linker later.”*

---

### ️ **2. Linker Invoked**

Now the **linker (link.exe)** takes:

```
main.obj + math.lib → final.exe
```

The linker has **three key responsibilities**:

1. **Symbol Resolution**

   * Matches **function declarations** to **function definitions**.
   * Example:

     * From `main.obj`: needs `Add`
     * From `math.lib`: defines `Add`
     * ✅ Linker connects them.

2. **Address Fixups / Relocation**

   * Every `.obj` file has its own **relative addresses**.
   * The linker assigns **absolute memory addresses** for all code and data.
   * Example: function `Add()` may be placed at address `0x401000` inside final `.exe`.

3. **Code Merging**

   * Linker **copies** the machine code for all required functions from `.lib` into `.exe`.
   * Only needed parts are included (unused functions are ignored → *dead code elimination*).

---

###  **3. Library Structure**

A `.lib` file is basically an **archive** of `.obj` files:

```
math.lib = { add.obj, subtract.obj, multiply.obj }
```

When the linker sees you called `Add()`, it pulls **only add.obj** from the library.

---

###  **4. Result**

The linker produces:

```
Final Executable: program.exe
```

`program.exe` now contains:

* Code from all `.obj` files
* Code from all **used** functions inside `.lib`
* All **symbols resolved and relocated**

So when you run it, Windows **does not load any extra library** — it’s completely self-contained.

---

## **Visualization**

```
+------------------+       +-------------------+       +-------------------------+
| main.cpp         | --->  | main.obj          |       |                         |
| calls Add()      |       | unresolved symbol |       |                         |
+------------------+       +-------------------+       |                         |
                                                        |
+------------------+       +-------------------+        |
| MyMathLib.cpp    | --->  | add.obj           | -----> | MyMathLib.lib (archive) |
| defines Add()    |       | defines symbol    |        |                         |
+------------------+       +-------------------+        |
                                                        |
                                                        ↓
                                            +------------------------+
                                            | program.exe            |
                                            | [main + Add merged]    |
                                            +------------------------+
```

---

###  **Internal Example (Symbol Resolution Conceptually)**

| File     | Symbol | Type     | Status     |
| -------- | ------ | -------- | ---------- |
| main.obj | Add    | external | unresolved |
| add.obj  | Add    | defined  | resolved   |

When the linker runs, it **matches** these and merges the binary sections.

---

## **Example (C++ Static Linking)**

**math.h**

```cpp
#pragma once
int Add(int a, int b);
```

**math.cpp**

```cpp
#include "math.h"
int Add(int a, int b) {
    return a + b;
}
```

**main.cpp**

```cpp
#include <iostream>
#include "math.h"

#pragma comment(lib, "math.lib")  // Tell linker to use static library

int main() {
    std::cout << Add(3, 2);
    return 0;
}
```

**Build steps:**

```
cl /c math.cpp       → math.obj
lib math.obj /OUT:math.lib
cl main.cpp math.lib → main.exe
```

At this point:

* The linker merges `Add()`’s code into `main.exe`.
* If you delete `math.lib`, `main.exe` still runs fine.

---

## **Advantages of Static Linking**

 No runtime dependency — everything in one binary.
 Faster startup (no dynamic loading).
 Simpler deployment — just one `.exe` file.

---

## **Disadvantages**

 Larger file size.
 If you update library code, you must recompile `.exe`.
 Memory not shared between processes (each `.exe` has its own copy).

