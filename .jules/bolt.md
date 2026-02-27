## 2024-05-24 - Bulk Constant Decryption
**Learning:** Decrypting obfuscated constants individually in the interpreter's hot loop (e.g., in RK macros) is a major performance bottleneck due to repeated bitwise operations and pointer chasing. Transitioning to a one-time bulk decryption approach when a Proto is first entered significantly improves performance.
**Action:** Always check if obfuscation schemes can be moved to the "load time" or "first run" phase instead of the "execution" phase in performance-critical loops.

## 2024-05-24 - Localization of Hot Structure Fields
**Learning:** Repeatedly accessing fields like `cl->p->k` or `cl->p->inst_seed` in `luaV_execute` causes unnecessary memory dereferences. Caching these in local variables at the frame start provides measurable speedups.
**Action:** Localize frequently used pointer-chained fields at function entry points or loop headers.
