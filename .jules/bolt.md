## 2025-05-14 - [Initial Performance Baseline]
**Learning:** Current VM performance is hampered by on-the-fly instruction and constant decryption in every cycle of the dispatch loop.
**Action:** Implement pre-decryption phase during loading/parsing to move this overhead out of the hot path.

## 2025-05-14 - [Instruction Layout and ISA]
**Learning:** Custom ISA in virtualized blocks (~vinst) uses a layout: OP[0..5] | B[6..14] | A[15..22] | C[23..31]. Standard Lua 5.3 layout is: OP[0..5] | A[6..13] | C[14..22] | B[23..31].
**Action:** Ensure pre-decryption correctly transforms vcode to standard layout for efficient execution.
