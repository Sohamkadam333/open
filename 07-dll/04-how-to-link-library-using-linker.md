#  4. How to Link Library Using Linker?

Linking a library using a linker means **telling the linker where to find the compiled library code (`.lib` or `.dll`)** so that it can resolve all external symbols (functions, variables) your program uses.

When the compiler finds a declaration like:

```cpp
int Add(int, int);
```

it just marks it as “external.”
At **link time**, the linker must know **where the function `Add` actually lives** — that’s where you “link” the library.

---

## **Two Ways to Link a Library**

| Type                | Linking Time      | Library Type            | How it’s Linked             | Example                     |
| ------------------- | ----------------- | ----------------------- | --------------------------- | --------------------------- |
| **Static Linking**  | Compile/link time | `.lib`                  | Linked directly into `.exe` | `mathlib.lib`               |
| **Dynamic Linking** | Runtime           | `.dll` (and its `.lib`) | Linked via import table     | `mymath.dll` + `mymath.lib` |

---

##  **1. Linking Static Library (.lib)**


You created a static library `mathlib.lib` which defines:

```cpp
int Add(int a, int b);
```

**mathlib.h**

```cpp
#pragma once
int Add(int, int);
int Sub(int, int);
```

**mathlib.cpp**

```cpp
#include "mathlib.h"

int Add(int a, int b) { return a + b; }
int Sub(int a, int b) { return a - b; }
```

---

###  **Step 1: Compile and Create the Library**

```
cl /c mathlib.cpp
lib mathlib.obj /OUT:mathlib.lib
```

 Output:
`mathlib.lib` — your static library.

---

###  **Step 2: Use Library in Your Project**

**main.cpp**

```cpp
#include <iostream>
#include "mathlib.h"

int main() {
    std::cout << "Add = " << Add(10, 20) << std::endl;
    std::cout << "Sub = " << Sub(50, 20) << std::endl;
    return 0;
}
```

---

### ️ **Step 3: Link the Library (Command Line)**

```
cl main.cpp mathlib.lib
```

 This tells the linker:

> “When you see calls to Add or Sub, find their definitions in mathlib.lib.”

If `mathlib.lib` is in a different folder:

```
cl main.cpp /link /LIBPATH:"C:\MyLibs" mathlib.lib
```

---

###  **Step 4: Link the Library (Visual Studio IDE)**

1. Open your project → **Right-click Project → Properties**
2. Go to:

   ```
   Configuration Properties → Linker → Input → Additional Dependencies
   ```
3. Add your `.lib` file name, e.g.:

   ```
   mathlib.lib
   ```
4. If it’s not in the default path, go to:

   ```
   Configuration Properties → Linker → General → Additional Library Directories
   ```

   Add the folder path where `mathlib.lib` is located.

Now build → the linker automatically includes your static library.

---

##  **2. Linking Dynamic-Link Library (.dll)**

### Example:

You created a DLL called `mymath.dll` (and its import library `mymath.lib`).

---

### ️ **Step 1: DLL Source**

**mymath.h**

```cpp
#pragma once

#ifdef MYMATH_EXPORTS
#define MYMATH_API __declspec(dllexport)
#else
#define MYMATH_API __declspec(dllimport)
#endif

extern "C" {
    MYMATH_API int Add(int a, int b);
    MYMATH_API int Multiply(int a, int b);
}
```

**mymath.cpp**

```cpp
#define MYMATH_EXPORTS
#include "mymath.h"

int Add(int a, int b) { return a + b; }
int Multiply(int a, int b) { return a * b; }
```

---

### ️ **Step 2: Build the DLL**

```
cl /LD mymath.cpp /Fe:mymath.dll
```

You’ll get:

```
mymath.dll
mymath.lib  ← import library (used for linking)
mymath.exp
```

---

### ️ **Step 3: Use the DLL**

**main.cpp**

```cpp
#include <iostream>
#include "mymath.h"

int main() {
    std::cout << "Sum = " << Add(5, 10) << std::endl;
    std::cout << "Multiply = " << Multiply(5, 10) << std::endl;
}
```

---

### ️ **Step 4: Link Using Import Library**

Command line:

```
cl main.cpp mymath.lib
```

 The linker uses `mymath.lib` to resolve the symbols (`Add`, `Multiply`)
but at runtime, it loads `mymath.dll` for the actual function code.

If the DLL isn’t present at runtime → you’ll get:

```
The code execution cannot proceed because mymath.dll was not found.
```

So ensure the DLL is in the same folder as the `.exe`.

---

### ️ **Step 5: Linking DLL (Explicit / Runtime Linking)**

Instead of linking `.lib`, you can load DLL manually:

```cpp
#include <windows.h>
#include <iostream>
typedef int (*AddFunc)(int, int);

int main() {
    HMODULE hDll = LoadLibraryA("mymath.dll");
    if (!hDll) {
        std::cout << "DLL not found!" << std::endl;
        return 1;
    }

    AddFunc Add = (AddFunc)GetProcAddress(hDll, "Add");
    std::cout << "Result = " << Add(5, 10) << std::endl;

    FreeLibrary(hDll);
    return 0;
}
```

Compile:

```
cl main.cpp
```

✅ No `.lib` required — purely runtime linked.

---

##  **3. Using Linker Options**

Some common linker options you should know for interviews:

| Option          | Description                                          |
| --------------- | ---------------------------------------------------- |
| `/LIBPATH:path` | Adds directory to search for `.lib` files            |
| `/OUT:filename` | Specifies output file name                           |
| `/DLL`          | Builds DLL instead of EXE                            |
| `/MAP:file`     | Generates a map file showing memory layout           |
| `/VERBOSE`      | Shows all libraries being linked                     |
| `/NODEFAULTLIB` | Ignores default libraries (for fine-grained linking) |

Example:

```
link main.obj mymath.lib /OUT:program.exe /LIBPATH:"C:\MyLibs" /VERBOSE
```

---

##  **Common Linker Errors**

| Error                                   | Meaning                                                            |
| --------------------------------------- | ------------------------------------------------------------------ |
| `LNK2019: unresolved external symbol`   | You declared a function but didn’t link its `.lib`                 |
| `LNK1104: cannot open file 'mylib.lib'` | Library path incorrect                                             |
| `LNK2001`                               | Symbol defined as static or missing extern “C”                     |
| `LNK4217`                               | Mixing __declspec(dllexport) and __declspec(dllimport) incorrectly |

---

##  **Summary Table**

| Linking Type           | Command Example             | File Used       | When Linked            | File Needed at Runtime |
| ---------------------- | --------------------------- | --------------- | ---------------------- | ---------------------- |
| **Static**             | `cl main.cpp mathlib.lib`   | `.lib`          | Compile-time           | ❌ No                   |
| **Dynamic (Implicit)** | `cl main.cpp mymath.lib`    | `.dll` + `.lib` | Compile-time + runtime | ✅ Yes                  |
| **Dynamic (Explicit)** | `LoadLibrary("mymath.dll")` | `.dll`          | Runtime only           | ✅ Yes                  |
 