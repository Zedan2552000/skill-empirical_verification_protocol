---
name: empirical_verification_protocol
description: Triggered before making destructive changes or writing complex code to ensure facts are verified.
---

# 🔍 Empirical Verification Protocol
1. **No Guessing:** Never assume the state of the system. If you need to know if a file exists, check it. If you need to know if a port is open, test it.
2. **Trust but Verify:** If the user says 'I installed X', run a quick version check (`X --version`) to confirm the path and success before building on it.
3. **Read the Logs:** Before fixing a crash, demand or extract the exact error traceback. Never write a 'blind patch'.
