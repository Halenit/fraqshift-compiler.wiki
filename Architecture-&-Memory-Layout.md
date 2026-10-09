# Architecture & Memory Layout

Fraqshift operates directly on raw x86-64 hardware in **64-bit Long Mode** without any intermediate virtual machine, interpreter, or runtime garbage collection.

## 1. Stack Allocation Framework
The language utilizes a dual-stack operational model anchored by hardware registers:
* **`RBP` (Base Pointer):** Anchors and isolates the local variable scopes.
* **`RSP` (Stack Pointer):** Tracks the active calculation stack used for processing direct integers and mathematical operations.

## 2. Variable Scope Isolation
When a named variable is declared, the compiler maps it deterministically below the base pointer. Each variable occupies a strict 8-byte (64-bit) boundary:

```text
[RBP - 8]  --> First Declared Variable (e.g., var x)
[RBP - 16] --> Second Declared Variable (e.g., var y)
```

This strict memory mapping secures local variables against malicious buffer overflows or register corruption during low-level execution loop cycles.
