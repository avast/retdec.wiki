Capstone2LlvmIr library translates given binary data to sequences of LLVM IR instructions. It uses [Capstone Engine](http://www.capstone-engine.org/) to disassemble the data into assembly instructions, and then uses C++ routines to generate LLVM IR sequences equivalent to these assembly instructions.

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

See [Capstone2LlvmIrTool](https://github.com/avast-tl/retdec/tree/master/src/capstone2llvmirtool) or [Bin2LlvmIr's decoder module](https://github.com/avast-tl/retdec/tree/master/src/bin2llvmir/optimizations/decoder) to see how Capstone2LlvmIr is used.

