## 2025-05-15 - Bytecode Pre-decryption Optimization

**Learning:** The Lua VM loop in this modified version (`lua533_modified`) suffered from significant overhead due to per-instruction decryption of obfuscated bytecode and constants. Moving this decryption to a one-time `luaV_predecrypt` function during the loading phase (`lundump.c`) or parsing phase (`lparser.c`) significantly improves performance.

**Action:** Implement upfront recursive pre-decryption for `Proto` structures. Mark pre-decrypted prototypes using a bitmask flag (`PROTO_PREDECRYPTED` 0x02) in the `obfuscated` field. In the main VM loop (`luaV_execute`), skip decryption if this flag is set. Localizing `Proto` fields at the function entry/newframe labels further reduces indirection.

**Caution:** Floating-point constants should not be re-decrypted during this phase because the project's obfuscator (`lobfuscator.c`) avoids encrypting them to prevent precision issues; re-decrypting them causes data corruption.
