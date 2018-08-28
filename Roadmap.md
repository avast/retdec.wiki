See [CHANGELOG.md](https://github.com/avast-tl/retdec/blob/master/CHANGELOG.md) for a list of finished tasks.

# Mid-term Plan

A mid-term plan (month or two) sorted in order in which we will go through it:
* Polish/clean all the source code a little bit.
* Refactor `capstone2llvmir` - release `v2.0` with stable and clean API, hide implementation details from public API ([#115](https://github.com/avast-tl/retdec/issues/115)).
* Analyze outputs from reported issues and a few binaries representative for every supported architecture, identify major problems in output quality, solve them.
* Analyze cases when LLVM optimizations work against us and try to solve them (e.g. [#169](https://github.com/avast-tl/retdec/issues/169)).
* Decompilation of x86-64 ([#9](https://github.com/avast-tl/retdec/issues/9)).
* Decompilation of 64-bit ARM.

# Longer-term Plan

Things from here will eventually be moved to _Mid-term plan_, new tasks will be added:
* Improve and expand available documentation.
* Try to use LLVM PDB parser instead of our `pdbparser` library.
* Decompilation of 64-bit MIPS.
* Decompilation of 64-bit PowerPC.
* ...