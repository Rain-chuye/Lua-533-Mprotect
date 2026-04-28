## 2025-05-22 - Bytecode Pre-decryption and VM Localization

**学习：** In a modified Lua VM with custom instruction/constant obfuscation, performing decryption at runtime for every instruction fetch and constant access is extremely expensive. By pre-decrypting the bytecode and constants into memory once during the loading phase (and marking the prototype as pre-decrypted), we can eliminate this overhead during the execution hot path. Additionally, localizing frequently accessed `Proto` fields (code, k, op_map, inst_seed) in the `luaV_execute` function significantly reduces pointer indirection and improves cache locality.

**操作：** For performance-critical VMs or interpreters with runtime security layers, always look for opportunities to shift work from the execution phase to the loading/compilation phase. Use bitmasks on internal structures (like `Proto`) to track the state of these transformations. Always localize pointers to avoid repeated member access within tight loops.
