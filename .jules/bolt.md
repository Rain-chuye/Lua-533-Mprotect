## 2024-05-24 - [Lua VM Optimization: Pre-decryption]
**Learning:** In obfuscated VMs where instructions and constants are decrypted at runtime, the decryption overhead in the hot loop is significant. Decrypting them once per prototype in-place yields substantial performance gains.
**Action:** Always check if an obfuscated VM allows for one-time pre-decryption of its bytecode and constants before entering the execution loop.

## 2024-05-24 - [Binary Artifacts in Repository]
**Learning:** Compiled object files (.o) and archives (.a) should never be committed to the source repository as they cause bloat and are non-portable.
**Action:** Ensure that all build artifacts are deleted before submitting changes.
