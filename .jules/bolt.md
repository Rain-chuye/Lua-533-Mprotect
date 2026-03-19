## 2025-05-14 - Instruction and Constant Pre-decryption in VM

**Learning:** Moving bytecode and numerical constant decryption from the runtime hot loop to the loading/parsing phase significantly reduces CPU overhead. In this custom obfuscated Lua 5.3.3 VM, runtime decryption accounted for a substantial portion of execution time. However, it is critical to align pre-decryption logic with the specific obfuscator's behavior (e.g., this obfuscator only encrypts integers, leaving floats in plain text).

**Action:** Always verify if constants are actually encrypted before applying pre-decryption. Recursive pre-decryption should be integrated immediately after the obfuscation/loading step to ensure thread safety and that the fast execution path is always available.
