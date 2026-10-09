# Hardware Interfacing & Graphics

Fraqshift features specialized execution tokens built to communicate directly with hardware interfaces without invoking heavy operating system calls.

## 1. VGA Streaming

### `data.string "[text]"`
Defines a static text stream. The compiler translates the string into a sequence of native immediate moves to optimize raw screen mapping.

### `sys.out`
Streams the most recently declared string directly into the physical VGA text-buffer memory interface at address **`0xB8000`** using native position-independent instructions.

### `sys.print_int`
Pops a 64-bit integer from the calculation stack, executes a base-10 conversion loop backward inside a stack buffer, and streams the ASCII digits directly to the graphics monitor terminal in **bright AI green**.

### `sys.print_char`
Pops an ASCII character byte from the execution stack and outputs a single character straight onto the active VGA text matrix grid.
