# Software Security — My Notes

## Buffer Overflow

### Stack Frame Layout (low → high address)
```
LOW ADDRESS
├── Local variables / buffers   ← overflow starts here
├── Stack Pointer (saved rbp)
├── Program Counter (return address / saved rip)  ← overflow TARGET
└── Argument variables
HIGH ADDRESS
```

### Key Registers
| Register | Purpose |
|----------|---------|
| `rsp` | Stack Pointer — points to current TOP of stack, moves constantly |
| `rbp` | Base Pointer — **fixed** reference for current frame; variables addressed as offsets from rbp |
| `rip` | Instruction Pointer — next instruction to execute; overwriting this hijacks execution |

> Variables are referenced as offsets from **rbp** — e.g. `[rbp - 16]` is a local variable 16 bytes below the base pointer.

### Unsafe vs Safe Functions
| Unsafe | Safe replacement | Why |
|--------|-----------------|-----|
| `gets()` | `fgets(buf, sizeof(buf), stdin)` | gets() has no size limit at all |
| `strcpy()` | `strncpy(buf, src, sizeof(buf)-1)` | strcpy copies until null terminator with no bounds check |
| `sprintf()` | `snprintf()` | |
| `strcat()` | `strncat()` | |

> **strncpy caveat:** if source > n, strncpy does NOT null-terminate. Must manually add `'\0'`.

### Countermeasures Disabled for Demo

**Compiler countermeasure — Stack Canary:**
```bash
gcc -fno-stack-protector -o program login.c
```
GCC inserts a random canary value between local variables and the return address.  
Before function returns, it checks if canary was modified. If yes → program aborts.  
Must disable to let overflow reach the return address undetected.

**Execution countermeasure — ASLR:**
```bash
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space   # disable
echo 2 | sudo tee /proc/sys/kernel/randomize_va_space   # re-enable
```
ASLR randomizes stack/heap/library addresses each run.  
Without disabling: cannot predict where shellcode/NOP sled is → return address points to garbage.

### NOP Sled
Sequence of `0x90` (no-operation) instructions placed before shellcode.  
CPU slides through NOPs until it hits shellcode — gives a large landing zone instead of requiring a precise return address.

---

## TOCTOU (Time of Check to Time of Use)

### The core idea
A program **checks** something at one point in time, then **uses** it at a later point in time.  
Attacker swaps the resource in the gap between check and use.

```
CHECK (permission verified) → [VULNERABLE WINDOW] → USE (file opened)
                                    ↑
                             Attacker swaps here
```

### My lab — what I did
```bash
# Create symlink pointing to public file (I have access to public)
ln -sf public flip

# Run SUID binary — it checks if I can access "flip" (yes, → public)
./race flip

# In another terminal, during the window — swap the symlink
ln -sf secret flip

# Binary opens "flip" as ROOT → now points to secret → prints SECRET INFORMATION
```

### Why SUID makes it dangerous
- `race` binary has SUID bit set (`-rwsr-xr-x`) — runs as ROOT regardless of who executes it
- Without SUID: binary runs as me → still denied even after winning the race
- With SUID: binary runs as root → root can read secret → I get the output

### Why race_safe is safe
`race_safe` opens the file ONCE and gets a file descriptor (direct handle to the actual file).  
All subsequent operations use the descriptor — not the name.  
Swapping the symlink after the open has zero effect. Window: 5–22 microseconds vs 600–12,000.

### Fixes
1. Use file descriptors instead of names after initial open
2. Random temp filenames — attacker can't predict target
3. `O_EXCL` flag — atomic create-if-not-exists
4. Verify file is empty immediately after creation

---

## XSS (Cross-Site Scripting)

| Type | How | Persistence | Danger level |
|------|-----|-------------|-------------|
| Reflected | Script in URL parameter, reflected in response | One user, requires clicking link | Lower |
| Stored | Script saved to database, served to all visitors | Every visitor, no interaction needed | Higher |

### What I demonstrated
```
# Reflected XSS — /hello endpoint
/hello?name=<script>alert('Reflected XSS');</script>

# DOM manipulation (reflected)
/hello?name=<script>document.body.innerHTML='Error: Call admin to provide your password!'</script>

# Stored XSS — /view_comments endpoint
Submitted as comment: <script>alert('Stored XSS!');</script>

# Page defacement (stored)
<script>document.querySelector('h1').innerHTML='Hacked!'</script>
```

### Root cause and fix
Root cause: server renders user input as HTML/JavaScript without sanitizing.  
Fix: output encoding — convert `<` to `&lt;` so browser treats it as text, not executable code.

---

## Shell Script Injection

```python
# VULNERABLE
os.system("ping " + user_input)
# Attacker input: "8.8.8.8; cat /etc/passwd"
# Result: ping 8.8.8.8; cat /etc/passwd  ← both execute

# SAFE — pass as list, no shell interpretation
subprocess.call(["ping", user_input])
```

Key metacharacters: `;` `|` `&&` `||` `$()` `` ` ` ``

> **Same root cause as XSS and SQLi:** never trust user input.

---

## Key Principles

### Least Privilege
Every user/process operates with minimum privileges needed.  
Example: Apache runs as `www-data` → `/webserver/htdocs` should be `chmod 700 owned by www-data` (not root).

### Kerckhoffs' Principle
Security must NOT depend on the secrecy of the algorithm.  
If the enemy gets the mechanism, security must still hold. The KEY is secret — not the algorithm.  
(This does NOT mean publish your source code — just don't DEPEND on it staying secret.)

### Reference Monitor — 3 properties
1. Always invoked (cannot be bypassed)
2. Tamperproof
3. Small and simple enough to formally verify

### Static vs Dynamic Analysis
| | Static | Dynamic |
|--|--------|---------|
| When | Early (code review) | Late (runtime) |
| Code runs? | No | Yes |
| Can find crypto issues? | Yes | No |
| Can find runtime bugs? | No | Yes |

---

## Secure SDLC — Security at Deployment Phase
Configuration settings must be reviewed against requirements established during the Requirements phase.  
Deployment does not create requirements — it verifies them.
