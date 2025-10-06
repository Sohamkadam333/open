#  1. What is meant by a Library?
A **library** is a collection of precompiled code (functions, classes, variables, and resources) that can be **reused** by multiple programs.
It’s like a toolbox — instead of rewriting the same function again and again, you keep it in a library and link it whenever needed.

In C/C++ and Windows programming, there are two major types of libraries:

1. **Static Libraries (.lib)**
2. **Dynamic-Link Libraries (.dll)**

---

##  **1. Static Library (.lib)**

A **static library** is linked into your application **at compile/link time**.
That means all the functions and data from the `.lib` file are **copied** directly into your `.exe` during the linking process.

**Advantages:**

* Faster execution (no runtime dependency on DLLs)
* Easier distribution (only `.exe` file needed)
* Good for small utilities

**Disadvantages:**

* Larger executable size
* Harder to update (you must rebuild every program that uses it)

**mathlib.h**

```cpp
// mathlib.h
#pragma once

int Add(int a, int b);
int Multiply(int a, int b);
```

**mathlib.cpp**

```cpp
// mathlib.cpp
#include "mathlib.h"

int Add(int a, int b) {
    return a + b;
}

int Multiply(int a, int b) {
    return a * b;
}
```

You compile these two into a **static library:**

```
cl /c mathlib.cpp
lib mathlib.obj /OUT:mathlib.lib
```

**main.cpp (using library)**

```cpp
#include <iostream>
#include "mathlib.h"
using namespace std;

int main() {
    cout << "Sum = " << Add(3, 5) << endl;
    cout << "Product = " << Multiply(3, 5) << endl;
    return 0;
}
```

Compile and link:

```
cl main.cpp mathlib.lib
```

Here, `mathlib.lib` is statically linked → the final `.exe` includes the code from the library.

---

## **2. Dynamic-Link Library (DLL)**

A **Dynamic-Link Library (DLL)** is loaded at **runtime** rather than compile time.
Multiple applications can share the same DLL file in memory.

In Windows, DLLs have the `.dll` extension and often come with an **import library** (`.lib`) that helps during linking.

**Advantages:**

* Smaller executable size
* Easy updates (you can replace DLLs without recompiling)
* Shared memory between processes (saves RAM)

Disadvantages:**

* Slightly slower startup (due to runtime linking)
* Requires DLL presence at runtime, else “Missing DLL” error

---

## **Example – Creating and Using a DLL**

### Step 1: Create DLL source files

**mymath.h**

```cpp
// mymath.h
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
// mymath.cpp
#define MYMATH_EXPORTS
#include "mymath.h"

int Add(int a, int b) {
    return a + b;
}

int Multiply(int a, int b) {
    return a * b;
}
```

Compile into DLL:

```
cl /LD mymath.cpp /Fe:mymath.dll
```

This creates:

```
mymath.dll
mymath.lib
mymath.exp
```

---

### Step 2: Use the DLL in another project

**main.cpp**

```cpp
#include <iostream>
#include "mymath.h"
using namespace std;

int main() {
    cout << "Sum = " << Add(10, 20) << endl;
    cout << "Product = " << Multiply(10, 20) << endl;
    return 0;
}
```

Compile and link using import library:

```
cl main.cpp mymath.lib
```

Make sure `mymath.dll` is in the same directory as the executable.

---

### **Step 3: Load DLL Manually (Advanced – Runtime Linking)**

You can also load a DLL manually at runtime using the **Win32 API**:

```cpp
#include <windows.h>
#include <iostream>
using namespace std;

typedef int (*AddFunc)(int, int);

int main() {
    HMODULE hDll = LoadLibraryA("mymath.dll");
    if (!hDll) {
        cout << "DLL not found!" << endl;
        return 1;
    }

    AddFunc Add = (AddFunc)GetProcAddress(hDll, "Add");
    if (Add) {
        cout << "Result: " << Add(5, 10) << endl;
    }

    FreeLibrary(hDll);
    return 0;
}
```

This is known as **explicit linking**.

---

## Summary Table

| Type            | File Extension | Linking Time | File Size | Updatable | Example       |
| --------------- | -------------- | ------------ | --------- | --------- | ------------- |
| Static Library  | `.lib`         | Compile-time | Larger    | No        | `mathlib.lib` |
| Dynamic Library | `.dll`         | Run-time     | Smaller   | Yes       | `mymath.dll`  |