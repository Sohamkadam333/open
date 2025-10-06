#  3. Working of Linker

The **linker** is a system utility (like `link.exe` in Visual Studio) that takes multiple **object files (`.obj`)** and **libraries (`.lib`, `.dll`)**, resolves all symbol references, assigns final memory addresses, and produces a **final executable (`.exe`) or dynamic library (`.dll`)**.

In short:

> The linker “glues” all compiled pieces together into a single program.

---

##  **Big Picture of the Build Process**

```
┌────────────┐        ┌────────────┐        ┌──────────────┐        ┌───────────────┐
│ Source (.cpp)│ ---> │ Compiler   │ ---> │ Object (.obj) │ ---> │ Linker (link.exe)│
└────────────┘        └────────────┘        └──────────────┘        └───────────────┘
                                                                          │
                                                                          ▼
                                                                    Final .exe / .dll
```

###  Step 1: **Input Gathering**

The linker takes:

* All your **object files (.obj)**
* All **libraries (.lib / .dll)**
* And sometimes **startup code** (CRT startup functions like `_mainCRTStartup`)

Example command (MSVC):

```
link main.obj math.obj kernel32.lib user32.lib /OUT:program.exe
```

---

### Step 2: **Symbol Table Creation**

Each object file contains:

* **Defined symbols** → things the file defines (functions, global vars)
* **Undefined symbols** → things it uses but doesn’t define

Example:

```cpp
// main.cpp
int Add(int, int);  // declared but not defined here
int main() {
    return Add(5, 6);
}
```

After compiling, `main.obj` says:

> “I have a reference to symbol `Add`, but I don’t know where it’s defined.”

`math.obj` says:

> “I define symbol `Add`.”

The linker reads symbol tables from all `.obj` and `.lib` files, and **matches undefined to defined symbols**.

---

### Step 3: **Symbol Resolution**

Now, the linker resolves all symbol references:

 Found? → Replace the reference with the correct address.
 Not found? → Emit **unresolved external symbol** error.

Example:

```
LNK2019: unresolved external symbol Add referenced in function main
```

If you forget to include `math.lib` during linking, you’ll get this error.

---

###  Step 4: **Address Binding (Relocation)**

Each object file was compiled **independently**, so they assume they start at address `0x0000`.
Now the linker must **recalculate all addresses** to fit them into one continuous program space.

This process is called **relocation**.

Example:

```
main.obj -> code starts at 0x1000
math.obj -> code starts at 0x2000
```

If `main.obj` calls `Add()` (which is at address `0x2000` now), linker updates the call instruction’s address.

This ensures all function calls and global variable accesses point to **real physical memory addresses** in the final executable.

---

###  Step 5: **Section Merging**

Each object file has sections like:

* `.text` → code section
* `.data` → initialized data
* `.bss` → uninitialized data
* `.rdata` → read-only data

The linker merges these sections from all object files:

```
main.obj(.text) + math.obj(.text) → program.exe(.text)
```

This creates one continuous code section in the final binary.

---

###  Step 6: **Runtime Library Linking**

The linker also adds:

* **C runtime startup code (CRT):** `_mainCRTStartup`
* **System libraries:** `kernel32.lib`, `user32.lib`, etc.

These provide the glue between your C++ code and the Windows API or OS loader.

Example:

```cpp
int main() { ... }
```

Your `main()` isn’t the actual entry point — the CRT startup function calls it after initializing memory, heap, etc.

---

###  Step 7: **Import and Export Table Creation (For DLLs)**

If you are building a DLL, the linker:

* Adds an **export table** (list of functions that are exposed to other apps)
* Generates an **import library (.lib)** for others to link against

If you are building an EXE that uses DLLs:

* It builds an **import address table (IAT)** to tell Windows what DLLs and functions must be loaded at runtime.

Example (DLL import):

```cpp
extern "C" __declspec(dllimport) int Add(int, int);
```

The linker ensures that the call to `Add()` is routed through the **IAT** entry corresponding to `Add()` in `mymath.dll`.

---

###  Step 8: **Output Generation**

Finally, the linker:

* Writes the merged sections, relocation info, and import/export tables
* Produces `.exe` or `.dll`
* Optionally produces a **map file** (`/MAP`) showing symbol addresses

Example:

```
link main.obj math.obj /OUT:program.exe /MAP:program.map
```

---

##  **Example Visualization**

```
Before Linking:
    main.obj → main(), calls Add()
    math.obj → defines Add()
    kernel32.lib → system startup & OS calls

After Linking:
    program.exe → [main() + Add() + system startup code + OS imports]
```

---

## 🔧 **Real Example**

### Files:

**main.cpp**

```cpp
#include <iostream>
int Add(int, int);
int main() {
    std::cout << Add(5, 6);
}
```

**math.cpp**

```cpp
int Add(int a, int b) { return a + b; }
```

---

### Build Commands (MSVC):

```
cl /c main.cpp
cl /c math.cpp
link main.obj math.obj /OUT:program.exe
```

**Process:**

1. `main.cpp` → `main.obj` (has unresolved symbol `Add`)
2. `math.cpp` → `math.obj` (defines `Add`)
3. `link.exe` merges both → `program.exe`

At runtime:

```
Output: 11
```

---

##  **Bonus: Linker Optimization**

Modern linkers perform:

* **Dead code elimination (remove unused functions)**
* **COMDAT folding (merge duplicate functions)**
* **Incremental linking (/INCREMENTAL flag)**
* **Whole Program Optimization (/LTCG – Link-Time Code Generation)**

This is why final executables are often smaller and faster.

