## 2025-05-15 - Lua Bytecode Pre-decryption Optimization

**Learning:** Decrypting instructions and constants in the hot path of a VM (every fetch) is extremely expensive (~29-57% overhead in this implementation). By implementing a one-time pre-decryption pass during loading/parsing and marking prototypes with a `PROTO_PREDECRYPTED` flag, we can bypass this overhead entirely during execution. Localizing `Proto` fields (code, opcode map, etc.) in `luaV_execute` further reduces pointer indirection costs.

**Action:** Always look for opportunities to move "one-time" work out of tight loops. In VMs, this often means pre-processing bytecode or constants. When modifying a custom VM with obfuscation, ensure that decryption logic remains consistent between the pre-processing phase and the runtime fallback.

**Performance Impact:**
- Baseline: Loop 100M: 1.542s, Table 10M: 2.255s
- Optimized: Loop 100M: 1.112s, Table 10M: 0.876s
- Improvement: ~28% (Tight loop) to ~61% (Table access)
