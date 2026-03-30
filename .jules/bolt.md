## 2024-05-24 - Pre-decryption for Obfuscated Lua VM

**Learning:** Instruction and constant decryption in the VM's hot loop is a major performance bottleneck for obfuscated runtimes. Shifting this to a one-time pre-decryption phase during prototype loading can yield massive speedups (~35-50%). Localizing frequently accessed `Proto` fields (code, k, op_map) further reduces indirection.

**Action:** When working with obfuscated interpreters, always look for opportunities to move runtime transformations (decryption, de-virtualization) to the load/parse phase. Use a bitmask flag in the object structure to track transformation state. Use `const` qualifiers for pre-decrypted constants to avoid redundant copies and enable compiler optimizations.
