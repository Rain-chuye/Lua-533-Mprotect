## 2025-05-14 - Bytecode and Constant Pre-decryption in Lua VM
**Learning:** Decrypting instructions and constants in the hot path of the VM loop adds significant overhead. Pre-deciphering them during the load phase (lundump) or compile phase (lparser) allows for a cleaner execution loop and better branch prediction. Also, avoid re-decrypting unencrypted floats to prevent precision loss.
**操作：** Move one-time initialization and decryption tasks out of the execution loop. Use bitmask flags in the Proto structure to track the state of in-memory representations.

## 2025-05-14 - Repository-specific Build Artifacts
**Learning:** This repository tracks binary object files (.o) in git. Running 'make clean' or 'make' can lead to large, unwanted diffs if these artifacts are not restored.
**操作：** Always run 'git restore path/to/*.o' before submitting if a build was performed in a directory that tracks binaries.
