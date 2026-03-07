## 2025-05-14 - Instruction and constant pre-decryption in VM
**Learning:** Instruction and constant pre-decryption in `lvm.c` eliminates overhead in the `luaV_execute` hot loop, reducing execution time by ~35% for arithmetic-heavy code.
**Action:** Always consider moving redundant runtime work (like decryption or field lookups) to the loading/parsing phase if it can be done safely.
