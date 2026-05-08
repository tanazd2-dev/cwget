# cwget

## Overview

`cwget` is a minimal file operation tool that supports copy, move, and rename using simple flags. It also includes a lightweight path alias system using `///` prefixes for faster navigation and scripting.

It behaves like standard system tools (`cp`, `mv`) but adds shorthand path expansion.

---

## Features

- Copy files and folders (`cp -rf`)
- Move files (`mv -f`)
- Rename files (`mv -f`)
- Built-in path aliases:
  - `///r` → `/`
  - `///h` → `$HOME`
  - `///usr` → `/usr` or `$PREFIX`
  - `///envusr` → `$SR`
- Silent execution (no extra output)
- Direct system exit codes

---

## Installation

```bash
chmod +x cwget
```

Optional system-wide install:
```bash
mv cwget /usr/local/bin/
```

---

## Usage

### Copy
```bash
cwget <source> -C <destination>
```

Example:
```bash
cwget ///h/file.txt -C ///h/backup/file.txt
```

---

### Move
```bash
cwget <source> -M <destination>
```

Example:
```bash
cwget ///h/file.txt -M ///r/tmp/file.txt
```

---

### Rename
```bash
cwget <source> -R <newname>
```

Example:
```bash
cwget ///h/old.txt -R ///h/new.txt
```

---

## Path Aliases

| Alias | Expands To |
|------|------------|
| `///r` | `/` |
| `///h` | `$HOME` |
| `///usr` | `/usr` or `$PREFIX` |
| `///envusr` | `$SR` |

---

## Behavior

- No help messages or UI output
- Overwrites files if required (system default behavior)
- Exit codes:
  - `0` → success
  - non-zero → error from underlying system command

---

## Philosophy

`cwget` is designed to be:
- Minimal
- Predictable
- Script-friendly
- Close to native system behavior
