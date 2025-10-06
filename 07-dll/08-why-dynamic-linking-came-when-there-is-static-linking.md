# **8. Why Dynamic Linking Came When Static Linking Already Existed**

> Dynamic linking was introduced to solve the major **limitations** of static linking — mainly **large executable size**, **redundant memory usage**, and **difficulty in updating libraries**.

---

## **Background**

In the early days of C/C++ and DOS-era systems, **static linking** was the default.
Every program carried its own copy of the runtime and libraries.

Example:

```
ProgramA.exe → contains printf(), strcpy(), malloc() etc.
ProgramB.exe → also contains its own copies of printf(), strcpy(), malloc()
```

This caused:

* Huge executables
* Wasted disk space
* Wasted RAM (each process loaded the same functions multiple times)
* Painful updates (bug fix = rebuild every executable)

Hence — **Dynamic Linking** was born.

---

## **What is Dynamic Linking?**

Dynamic Linking means the **library code is not copied into the executable**.
Instead, your program contains **references** to the shared library (like `.dll` on Windows or `.so` on Linux).

At **runtime**, Windows **loads that DLL into memory** (via the **loader**) and **binds** your function calls to it.

---

## **Why Dynamic Linking Was Introduced (Detailed Reasons)**

| #     | Reason                               | Explanation                                                                                          | Example / Impact                                                                |
| ----- | ------------------------------------ | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **1** | **Reduce executable size**           | Instead of embedding library code into every `.exe`, all programs share one `.dll`.                  | Multiple apps using `kernel32.dll` don’t each store it in their `.exe`.         |
| **2** | **Save system memory (RAM sharing)** | The OS loads the DLL only **once in memory**, and multiple processes share the same code pages.      | `MSVCRT.dll` (C runtime) is shared by hundreds of apps simultaneously.          |
| **3** | **Easy maintenance and patching**    | You can update or fix a DLL without recompiling the whole application.                               | If a security patch is released for `user32.dll`, no need to rebuild every app. |
| **4** | **Modularity and plugin support**    | Applications can load/unload modules dynamically at runtime using `LoadLibrary()` / `FreeLibrary()`. | Web browsers loading plugins (like `npchrome.dll`, `ffmpeg.dll`, etc.).         |
| **5** | **Faster builds**                    | Since code is not copied into each `.exe`, the linker does less work.                                | Large projects with many shared modules link faster.                            |
| **6** | **Language interoperability**        | Different languages (C++, C#, Python, etc.) can call into the same DLL using shared interfaces.      | COM objects and Win32 API functions are exposed via DLLs.                       |
| **7** | **Version flexibility (sometimes)**  | You can deploy new versions of a DLL for bug fixes or feature additions.                             | Apps automatically benefit from updated system DLLs.                            |

---

## **Static vs Dynamic Linking — Big Picture**

| Feature                    | Static Linking                       | Dynamic Linking                       |
| -------------------------- | ------------------------------------ | ------------------------------------- |
| **When linked**            | Compile/link time                    | Runtime                               |
| **File type**              | `.lib` (Windows) / `.a` (Linux)      | `.dll` (Windows) / `.so` (Linux)      |
| **Executable size**        | Large                                | Smaller                               |
| **Memory use**             | Each process has its own copy        | Shared between processes              |
| **Update library easily?** | ❌ No (need rebuild)                  | ✅ Yes (replace DLL)                   |
| **Speed**                  | Slightly faster (no runtime binding) | Slightly slower (needs loader fixups) |
| **Deployment**             | Easy (single file)                   | Requires DLL distribution             |
| **Example use case**       | Standalone tool, embedded app        | Windows APIs, browsers, office apps   |

---

## **Example Visualization**

### Static Linking

```
+------------------+
| App1.exe         | → Contains printf(), malloc()
+------------------+
| App2.exe         | → Contains printf(), malloc()
+------------------+
| App3.exe         | → Contains printf(), malloc()
+------------------+
  ↑ Each EXE has its own copy → waste of disk/RAM
```

### Dynamic Linking

```
+------------------+       +----------------------+
| App1.exe         |  ---> | MSVCRT.dll           |
| App2.exe         |  ---> | (shared once in RAM) |
| App3.exe         |  ---> |                      |
+------------------+       +----------------------+
```

→ All three share **the same code pages** of `MSVCRT.dll` in memory.

---

## **Windows Example: The Win32 API**

Windows itself is built on **dynamic linking**.
Core system functionalities are provided as DLLs:

| DLL            | Purpose                                 |
| -------------- | --------------------------------------- |
| `kernel32.dll` | File I/O, memory, process management    |
| `user32.dll`   | Windows GUI elements (buttons, dialogs) |
| `gdi32.dll`    | Graphics and drawing                    |
| `advapi32.dll` | Registry, security APIs                 |
| `ws2_32.dll`   | Networking (Winsock)                    |

Imagine if every `.exe` contained all that code statically — Windows would need hundreds of gigabytes.

---

## **Real-World Analogy**

Think of **static linking** as:

> Everyone carrying their own copy of the same book.

Think of **dynamic linking** as:

> Everyone sharing a **library** (no pun intended!) with one master copy.

---

## **When Dynamic Linking Makes Sense**

 When multiple apps share the same functionality.
 When you need runtime loading/unloading.
 When memory efficiency and modularity are priorities.
 When you want to update code without recompiling everything.

---

## **When to Still Prefer Static Linking**

 Embedded systems (no OS loader or dynamic support).
 Security-sensitive tools (avoid DLL injection).
 Portable command-line utilities (single binary).

