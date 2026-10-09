# Data & Arithmetic Reference

Fraqshift uses stack-based calculation tokens. Operations pop data from the execution stack, execute processing directly in CPU hardware registers, and push the results back.

## 1. Data Declarations

### `var [name] = [integer]`
Allocates a unique stack slot and initializes it with an immediate value.
* **NASM Mapping:** `mov rax, value` -> `mov [rbp - offset], rax`

### `data.var [name]`
Fetches the value from the variable's isolated slot and pushes it onto the execution stack.
* **NASM Mapping:** `mov rax, [rbp - offset]` -> `push rax`

### `data.int [integer]`
Pushes a direct 64-bit raw literal integer onto the calculation stack.
* **NASM Mapping:** `mov rax, value` -> `push rax`

---

## 2. Mathematical Tokens

### `sys.add [integer]`
Pops the top value from the stack, adds the immediate integer, and pushes the sum.
* **NASM Mapping:** `pop rax` -> `add rax, value` -> `push rax`

### `sys.sub [integer]`
Pops the top value, subtracts the immediate integer, and pushes the result.
* **NASM Mapping:** `pop rax` -> `sub rax, value` -> `push rax`

### `sys.mul [integer]`
Pops the top value, multiplies it via signed hardware multiplication (`imul`), and pushes the product.
* **NASM Mapping:** `pop rax` -> `mov rbx, value` -> `imul rax, rbx` -> `push rax`

### `sys.div [integer]`
Pops the top value, clears `RDX` for division safety, divides `RAX` by the immediate integer, and pushes the quotient. *Note: Division by zero triggers a strict compile-time error.*
* **NASM Mapping:** `pop rax` -> `mov rbx, value` -> `xor rdx, rdx` -> `idiv rbx` -> `push rax`
