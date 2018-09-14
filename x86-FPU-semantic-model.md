This wiki page describes how x86 FPU (x87) instructions' semantics is modeled in _capstone2llvmir_ library.

# x86 FPU intro

* FPU has 8 registers, `st0` to `st7`.
* Registers form a stack.
* `st(0)` denotes register at the top of the stack (this is not the same thing as `st0` in linearized register representation), `st(i)` denotes register at distance `i` from the top of the stack.
* Numbers are pushed onto the stack from memory, and popped off the stack to memory.
* FPU instructions generally work on:
  * Single register on top of the stack - st(0).
  * Two registers on top of the stack - st(0), st(1).
  * Two registers, one on top of the stack - `st(0)`, one on specified offset `i` from the top of the stack - `st(i)`.
* Example:
```
fld qword [a]       ; st(0) = a
fld qword [b]       ; st(0) = b,         st(1) = a
fld qword [c]       ; st(0) = c,         st(1) = b, st(2) = a
fmul st(0), st(2)   ; st(0) = c * a,     st(1) = b, st(2) = a
fmulp st(1), st(0)  ; st(0) = b * c * a, st(1) = a
```

# x86 FPU in Capstone

* Registers: 
  * Data: `X86_REG_ST0`, `X86_REG_ST1`, `X86_REG_ST2`, `X86_REG_ST3`, `X86_REG_ST4`, `X86_REG_ST5`, `X86_REG_ST6`, `X86_REG_ST7`
  * FPU status register: `X86_REG_FPSW`
  * FPU tag registers: missing?
  * FPU control register: missing?
* Instructions:
  * All x86 FPU instruction are represented.
  * 