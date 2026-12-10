# Security audit: nickdiego/compiledb

Date: 2026-12-10 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 3 issue(s): 2 critical, 1 high.

## Findings

### 1. [CRITICAL] Command injection via shell=True

**CWE-78** | `compiledb/utils.py` line 6

User input passed to a shell command. Attacker can execute arbitrary OS commands.

```
return subprocess.Popen(cmd, encoding=encoding, shell=True, **kwargs)
```

**Fix:** Use subprocess.run(['cmd', arg], shell=False). Never build shell strings from input.
---

### 2. [CRITICAL] Command injection via shell=True

**CWE-78** | `compiledb/utils.py` line 12

User input passed to a shell command. Attacker can execute arbitrary OS commands.

```
return subprocess.Popen(cmd, shell=True, **kwargs)
```

**Fix:** Use subprocess.run(['cmd', arg], shell=False). Never build shell strings from input.
---

### 3. [HIGH] Path traversal via unsanitized input

**CWE-22** | `tests/common.py` line 37

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
return open(full_path(relpath), 'a+')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---
