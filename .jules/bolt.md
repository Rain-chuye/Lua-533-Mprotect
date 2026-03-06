## 2025-05-14 - Instruction and Constant Pre-decryption in VM

**Learning:** Decrypting instructions and constants in the hot loop of a VM adds significant overhead. By pre-decrypting them during the loading phase and marking the prototype as `PREDECRYPTED`, we can eliminate this overhead during execution. In this modified Lua VM, this resulted in a ~30% performance gain for arithmetic-heavy code.

**Action:** When working with obfuscated or encrypted bytecode, always evaluate if decryption can be performed once at load-time rather than per-instruction. Use a bitmask flag in the function prototype to track pre-decryption state.
