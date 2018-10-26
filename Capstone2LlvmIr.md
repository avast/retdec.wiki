Capstone2LlvmIr library translates given binary data to sequences of LLVM IR instructions. It uses [Capstone Engine](http://www.capstone-engine.org/) to disassemble the data into assembly instructions, and then uses C++ routines to generate LLVM IR sequences equivalent to these assembly instructions.

**Basic design principle**: Assembly instruction translation must be performed by a simple mapping between Capstone instruction and LLVM IR sequence template. Variable template parts are generated using the information about concrete assembly instruction provided by Capstone representation. Complex reasoning about an entire LLVM IR module, or its modifications beyond the scope of the currently translated instruction must not be performed.

## General library structure

[![Capstone2LlvmIr diagram](https://github.com/avast-tl/retdec/wiki/images/capstone2llvmir-diagram.png)](https://github.com/avast-tl/retdec/wiki/images/capstone2llvmir-diagram.png)

There are several ways we can divide the library:
* Public vs. hidden parts:
    * Public interface headers in `include/retdec/capstone2llvmir`: all that library users need to see, no implementation, no data members, only the interface provided by the hidden implementation.
    * Hidden implementation in `src/capstone2llvmir`: hidden headers and implementation source files.
* Generic translators vs. concrete architecture modules:
    * Generic public translator with common translation interface (i.e. `Capstone2LlvmIrTranslator`).
    * Generic hidden translator implementation with common functionality (i.e. `Capstone2LlvmIrTranslator_impl`).
    * Architecture specific public translator headers with architecture specific extensions (e.g. `Capstone2LlvmIrTranslatorArm`).
    * Architecture specific hidden translator implementation with architecture specific functionality (e.g. `Capstone2LlvmIrTranslatorArm_impl`).
* Individual architecture specific implementation modules - these are the final translators that contain all the functionality to translate the given architecture.

## How to use Capstone2LlvmIr library

See comments in public headers for public interface documentation.

See [Capstone2LlvmIrTool](https://github.com/avast-tl/retdec/tree/master/src/capstone2llvmirtool) or [Bin2LlvmIr's decoder module](https://github.com/avast-tl/retdec/tree/master/src/bin2llvmir/optimizations/decoder) for examples of Capstone2LlvmIr usage.

## How Capstone2LlvmIr library works - basics

All architecture specific modules work basically the same. We demonstrate the process on translation of two x86 instructions `add eax, 0x1234` and `je 0x1000`.

First, translator module for the given architecture (x86 in this case) is created. It triggers the following actions:
1. Constructor accepts an LLVM IR module. Translator expects it to be empty, passing a non-empty module causes an undefined behavior.
2. Constructor initializes Capstone engine, and other internal structures it needs in order to work.
3. Constructor creates an architecture-specific environment in the given LLVM IR module:
    1. Special assembly to LLVM IR mapping global variable.
    ```llvm
    @_asm_program_counter = internal global i64 0
    ```
    Stores to this global are special - they always store integer values that denote an address of assembly instruction to which the subsequent LLVM IR sequence corresponds (i.e. from which it was created).
    ```llvm
    @_asm_program_counter = internal global i64 0
    ; ...
    ; add eax, 0x1234 @ 0x1000 
      store volatile i64 4096, i64* @_asm_program_counter
      ; ... LLVM IR sequence for the add instruction
    ; sub ebx, 0x1234 @ 0x1005
      store volatile i64 4101, i64* @_asm_program_counter
      ; ... LLVM IR sequence for the sub instruction
    ```
    2. Control-flow-related pseudo functions are generated.
    ```llvm
    ; void (i<architecture_size> target_address)
    declare void @__pseudo_call(i32)
    ; void (i<architecture_size> target_address)
    declare void @__pseudo_return(i32)
    ; void (i<architecture_size> target_address)
    declare void @__pseudo_branch(i32)
    ; void (i1 condition, i<architecture_size> target_address)
    declare void @__pseudo_cond_branch(i1, i32)
    ```
    These denote control-flow-changing operations - call, return, branch, conditional branch. All these operations have their equivalent instructions in LLVM IR, but we do not use them and generate calls to these pseudo functions instead. The problem with LLVM IR control flow instruction is that they require target labels to branch to - they do not accept targets in a form of integer addresses. Properly creating labels require complex reasoning about control flow in the entire module, and modifications of module outside the scope of sequence that is being currently generated - both go against the basic Capstone2LlvmIr design principle. These processes are to be performed by Capstone2LlvmIr users. In other words, Capstone2LlvmIr generates a semi-finished product that needs to be further analysed and modified.

    3. Architecture specific registers - all registers that the architecture contains are generated as global variables. E.g. for x86:
    ```llvm
    @eax = internal global i32 0
    @ecx = internal global i32 0
    ; ...
    @st0 = internal global x86_fp80 0xK00000000000000000000
    @st1 = internal global x86_fp80 0xK00000000000000000000
    ; ...
    ```
    4. Architecture specific [data layout](https://llvm.org/docs/LangRef.html#data-layout).
    5. Architecture-specific environment. E.g. pseudo functions used in [x86 FPU semantic model](https://github.com/avast-tl/retdec/wiki/x86-FPU-semantic-model).

Second, translator can be used to translate the given binary data, of a given size, on a given address, and place the result at the given position in the LLVM IR module.

Translating data `05 34 12 00 00` of size `5` at address `0x1000`, and placing the result at the beginning of `entry_point` function, x86 translator does the following:
1. Disassemble `05 34 12 00 00` using Capstone engine into `add eax, 0x1234`. Capstone does not provide only this text representation of an instruction, but various internal structures containing all the necessary information about the instruction. E.g. for `add eax, 0x1234`:
```
        General info:
                id     :  8 (add)
                addr   :  1000
                size   :  5
                bytes  :  05 34 12 00 00 
                mnem   :  add
                op str :  eax, 0x1234
        Detail info:
                R regs :  0
                W regs :  1
                        25 (eflags)
                groups :  0
        Architecture-dependent info:
                prefix :  00 00 00 00  (-, -, -, -)
                opcode :  05 00 00 00 
                rex    :  0
                addr sz:  4
                modrm  :  0
                sib    :  0
                disp   :  0
                sib idx:  0 (-)
                sib sc :  0
                sib bs :  0 (-)
                sse cc :  X86_SSE_CC_INVALID
                avx cc :  X86_AVX_CC_INVALID
                avx sae:  false
                avx rm :  X86_AVX_RM_INVALID
                op cnt :  2

                        type   :  X86_OP_REG
                        reg    :  19 (eax)
                        size   :  4
                        access :  CS_AC_READ + CS_AC_WRITE
                        avx bct:  X86_AVX_BCAST_INVALID
                        avx 0 m:  false

                        type   :  X86_OP_IMM
                        imm    :  1234
                        size   :  4
                        access :  CS_AC_INVALID
                        avx bct:  X86_AVX_BCAST_INVALID
                        avx 0 m:  false
```
2. Find translation routine that implements LLVM IR sequence template for the given Capstone assembly instruction (`X86_INS_ADD` in this case).

## How Capstone2LlvmIr library works - basics
