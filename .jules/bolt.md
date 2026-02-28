## 2025-05-22 - [Optimized VM by pre-decrypting obfuscated bytecode and constants]

**Learning:**
The custom Lua 5.3.3 VM uses an obfuscation system that decrypts every instruction and constant at runtime. This adds significant overhead to the hot loop of the interpreter. Hoisting this decryption logic out of `luaV_execute` and into a one-time "pre-decryption" phase upon the first execution of a `Proto` significantly improves performance.

**Action:**
Implemented `luaV_predecrypt` to perform in-place decryption of instructions, virtual code, and integer constants, and to resolve opcode remapping. Modified `luaV_execute` and related macros to skip decryption steps for pre-decrypted prototypes.

**Performance Impact:**
- Table access/assignment benchmark: ~32% speedup (1.046s -> 0.704s)
- Simple tight loop benchmark: ~36% speedup (2.032s -> 1.293s)
- Overall execution time for obfuscated code decreased by moving one-time costs out of the hot loop.
