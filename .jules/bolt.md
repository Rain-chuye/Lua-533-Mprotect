## 2025-03-24 - Pre-decryption in Obfuscated Lua VM

**Learning:** Decrypting bytecode and constants in the VM hot loop adds significant overhead (~35% in arithmetic benchmarks). Moving decryption to the prototype loading phase (pre-decryption) eliminates this runtime cost. Additionally, using `static` variables in the VM loop is a thread-safety hazard for multi-state environments.

**Action:** Prefer one-time initialization for immutable data (like obfuscated bytecode). When temporary storage is needed in the VM loop, utilize the existing per-prototype `scratch_base` or stack-allocated variables instead of `static` storage.
