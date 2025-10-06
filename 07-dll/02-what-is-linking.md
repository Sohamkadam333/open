#  2. What is Meant by Linking?

**Linking** is the process of **combining multiple object files and libraries** into a single executable or DLL.
It’s performed by a special program called the **linker** (e.g., `link.exe` in MSVC).

After your source code is compiled into object files (`.obj`), the linker takes:

* Your program’s object files
* Any libraries (`.lib`, `.dll`)
* Startup code (provided by compiler)
* System libraries (like `kernel32.lib`)

and merges them into **a final executable (`.exe`) or DLL**.

---

## **Simplified Build Process**

```
main.cpp  --->  main.obj
math.cpp  --->  math.obj
                ↓
          [ Linker Combines ]
                ↓
             program.exe
```

At a high level:

1. **Compiler Phase:**
   Converts `.cpp` → `.obj` (machine code + symbol info).

2. **Linker Phase:**
   Resolves all symbols and joins object files/libraries → `.exe` or `.dll`.

---

## **Key Concept – Symbol Resolution**

When you write code like:

```cpp
int main() {
    int result = Add(2, 3);
    return 0;
}
```

The compiler doesn’t know where `Add()` is defined.
It just notes:

> “There’s an external symbol called `Add` that I’ll need at link time.”

At **linking time**, the linker searches:

* In all `.obj` files and `.lib` files
* Finds the compiled definition of `Add()`
* Merges it into the final binary

If it **cannot find** it → linker throws:

```
unresolved external symbol "Add"
```

---

## **Types of Linking**

There are **two major types** of linking:

| Type                | Performed When           | Library Type | How it Works                                 |
| ------------------- | ------------------------ | ------------ | -------------------------------------------- |
| **Static Linking**  | At **compile/link time** | `.lib`       | Library code is copied into final executable |
| **Dynamic Linking** | At **runtime**           | `.dll`       | Executable loads DLL functions at runtime    |

Let’s understand both.

---

##  **1. Static Linking**

In **static linking**, all code from the libraries is embedded into your `.exe`.
Once linked, the program doesn’t depend on any external `.dll` at runtime.

### Example

**addlib.cpp**

```cpp
int Add(int a, int b) {
    return a + b;
}
```

Compile to object:

```
cl /c addlib.cpp
lib addlib.obj /OUT:addlib.lib
```

**main.cpp**

```cpp
#include <iostream>
int Add(int, int);  // Declaration

int main() {
    std::cout << "Sum = " << Add(10, 20);
}
```

Link statically:

```
cl main.cpp addlib.lib
```

Result:

* `main.exe` now contains machine code for `Add()`.
* You can delete `addlib.lib` and still run the `.exe`.

---

##  **2. Dynamic Linking**

In **dynamic linking**, the linker does **not copy** the code from the library.
Instead, it keeps references to the DLL and loads it **at runtime**.

### Example

**mymath.cpp**

```cpp
#define MYMATH_EXPORTS
#include "mymath.h"

int Add(int a, int b) { return a + b; }
```

Compile:

```
cl /LD mymath.cpp /Fe:mymath.dll
```

**main.cpp**

```cpp
#include <iostream>
#include "mymath.h"

int main() {
    std::cout << "Sum = " << Add(2, 3);
}
```

Link using import library:

```
cl main.cpp mymath.lib
```

Result:

* `main.exe` depends on `mymath.dll`.
* If `mymath.dll` is missing → program won’t start.

---

## **Dynamic Linking Internals**

At runtime:

1. OS loader locates all dependent DLLs.
2. Loads them into memory.
3. Updates addresses of imported functions (via the **Import Address Table**).
4. Calls `DllMain()` (if defined).

If you use **LoadLibrary() / GetProcAddress()**, you perform **manual (explicit)** linking.

Example:

```cpp
#include <windows.h>
#include <iostream>
typedef int (*AddFunc)(int, int);

int main() {
    HMODULE dll = LoadLibraryA("mymath.dll");
    if (!dll) {
        std::cout << "DLL not found!\n";
        return 1;
    }
    AddFunc Add = (AddFunc)GetProcAddress(dll, "Add");
    std::cout << "Result = " << Add(4, 5);
    FreeLibrary(dll);
}
```

---

## **Visual Representation**

```
[Compilation]
main.cpp ---> main.obj
mymath.cpp ---> mymath.obj ---> mymath.lib/mymath.dll

[Linking]
main.obj + mymath.lib ---> main.exe
main.exe ---> loads mymath.dll at runtime
```

---

## **Common Linker Errors**

| Error                                 | Meaning                                           |
| ------------------------------------- | ------------------------------------------------- |
| `unresolved external symbol`          | Function declared but not found in any object/lib |
| `LNK2019`                             | Common unresolved external symbol in MSVC         |
| `LNK1104: cannot open file 'xyz.lib'` | Missing library during linking                    |
| `LNK2001`                             | Unresolved external variable or symbol            |

---

##  **Why Linking Exists**

Because large programs are modular.
You may compile hundreds of `.cpp` files independently — linking allows combining them efficiently and reusing shared libraries.

Without linking, you’d need to compile **everything** into one massive file each time — inefficient and unmaintainable.

