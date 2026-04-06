## 2025-05-14 - Instruction and Constant Pre-decryption in Lua VM
**Learning:** Instruction and numerical constant decryption in the hot loop of the virtual machine (luaV_execute) adds significant overhead. Localizing Prototype fields (code, op_map, k, etc.) after frame entry further reduces memory indirection.
**Action:** Use pre-decryption flags (PROTO_PREDECRYPTED) and localize hot pointers in VM loops to minimize per-instruction overhead.
