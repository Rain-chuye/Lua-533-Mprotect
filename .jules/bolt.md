## 2025-05-22 - [Lua VM Optimization: Instruction and Constant Pre-decryption]

**Learning:**
The custom Lua VM implementation uses per-instruction decryption and opcode remapping, which adds significant overhead to the main execution loop. In a hot loop (100M iterations), this overhead accounted for ~30-57% of execution time. Hoisting this decryption and remapping to the loading/parsing phase significantly improves performance without compromising the obfuscation's security during transmission or storage. Additionally, the custom ISA transformation for virtualized instructions (custom layout + bitwise NOT) must be carefully handled to maintain compatibility between pre-decrypted and non-pre-decrypted prototypes.

**Action:**
1. Move decryption of bytecode, virtual code, and integer constants to a one-time pre-decryption pass (`luaV_predecrypt`) during `lundump` or `lparser` phases.
2. Use a bitmask flag (`PROTO_PREDECRYPTED`) in the `Proto` struct to signal that the data is ready for fast execution.
3. Optimize the VM loop (`luaV_execute`) to skip redundant decryption/remapping when the flag is set.
4. Ensure the VM loop maintains a fallback path for non-pre-decrypted prototypes to prevent crashes.
5. Avoid committing binary artifacts (`.o` files) by cleaning the build directory or using specific git commands before submission.
