# Demo Lab 1 — Buffer Overflow

## What Was Demonstrated
Stack-based buffer overflow to overwrite a return address and redirect execution.

## Countermeasures Disabled

### 1. Stack Canary (compiler countermeasure)
```bash
gcc -fno-stack-protector -o vulnerable login.c
```
GCC inserts a random canary value between local variables and the saved return address.  
Before function returns, canary is checked — if modified (overflow occurred) → program aborts.  
Disabled so overflow can reach the return address undetected.

### 2. ASLR (execution/OS countermeasure)
```bash
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space   # disable for demo
echo 2 | sudo tee /proc/sys/kernel/randomize_va_space   # re-enable after
```
ASLR randomizes stack/heap addresses each run.  
Disabled so memory addresses are fixed and the NOP sled location is predictable.

## Stack Frame Layout
```
HIGH ADDRESS
├── Argument variables          (rbp + positive offset)
├── Saved rip (return address)  ← OVERFLOW TARGET
├── Saved rbp (prev frame)      ← rbp points here
├── Local buffers               ← overflow starts here (rbp - offset)
LOW ADDRESS                     ← rsp (stack pointer, moves constantly)
```

**rbp** is the stable reference — all local variables addressed as offsets from rbp.  
**rip** stores the return address — overwriting it redirects execution.  
**rsp** points to current stack top — moves constantly, not used for variable addressing.

## NOP Sled
```
[NOP NOP NOP ... NOP][SHELLCODE][PADDING][NEW_RETURN_ADDRESS]
```
NOP (`0x90`) = no operation, just advance to next instruction.  
Gives a large landing zone — if return address lands anywhere in the sled, CPU slides to shellcode.  
Needed because exact shellcode address is hard to predict.

## auth_flag Overflow (login.c scenario)
```
Stack layout in check_authentication():
LOW ADDRESS
├── auth_flag          ← declared first → lowest address → OVERFLOW TARGET
├── team_var[N]        ← must overflow through this to reach auth_flag
├── username_buffer[M] ← strcpy injection point
HIGH ADDRESS
```
To overwrite `auth_flag`: input must exceed `sizeof(username_buffer) + sizeof(team_var)`.  
Any non-zero byte in auth_flag grants access — doesn't need to be exactly 1.

## Root Cause
`strcpy()` copies source string to destination buffer with NO size check.  
If source > destination size → writes beyond buffer boundary into adjacent memory.  
Fix: use `strncpy(buf, src, sizeof(buf)-1)` and manually null-terminate.
