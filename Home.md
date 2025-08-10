# `inno.py` — Inno Setup Build Wrapper

## Overview
`inno.py` is a Python wrapper for the Inno Setup Compiler (`ISCC.exe`).  
It allows programmatic control of the build process for `.iss` scripts, with support for:
- Custom output folders and filenames
- Passing extra CLI commands to the compiler
- Error handling with custom exceptions
- Integration with Python logging

This module relies on:
- An **embedded** `ISCC.exe` (found in `libs/Inno6/ISCC.exe`)  
- The [`pyargman`](https://pypi.org/project/pyargman/) library for argument management
- The `runit` module for subprocess execution

---

## Dependencies
- Python 3.7+
- [`pyargman`](https://pypi.org/project/pyargman/)
- Inno Setup Compiler (`ISCC.exe`) — embedded in `libs/Inno6/`
- `runit.py` (part of the same package)

---

## Constants

| Name           | Type     | Description |
|----------------|----------|-------------|
| `current_folder` | `Path` | Absolute path to the folder containing `inno.py`. |
| `EXE_PATH`     | `Path`   | Path to the embedded Inno Setup Compiler executable (`ISCC.exe`). |

---

## Exceptions

### `Error`
Base exception for this module.  
Logs the provided message as an error.

```python
raise Error("An error occurred")
```

**Parameters**
- `msg` *(str)* — The error message.

---

### `BuildError(Error)`
Exception for build failures.  
Includes error code constants from the Inno Setup process.

| Constant                   | Value | Meaning |
|----------------------------|-------|---------|
| `SUCCESS`                  | 0     | Build completed successfully |
| `CLI_OR_INTERAL_ERROR`     | 1     | CLI argument error or internal compiler error |
| `SCRIPT_ERROR`              | 2     | `.iss` script compilation error |

**Parameters**
- `msg` *(str)* — Error description.
- `val` *(int)* — Error code.

---

## Classes

### `setup`
Encapsulates the build configuration and process for Inno Setup.

**Constructor**
```python
setup(script, outfolder="", outfile="", extra_commands=[])
```

**Parameters**
- `script` *(str or Path)* — Path to the `.iss` script file.
- `outfolder` *(str, optional)* — Output directory for the built installer.
- `outfile` *(str, optional)* — Output filename for the installer.
- `extra_commands` *(list, optional)* — Extra CLI arguments for `ISCC.exe`.

**Methods**

#### `get_cli_list() -> list`
Returns the compiler CLI command as a list of arguments.

---

#### `build() -> bool`
Runs the build process.

**Returns**
- `True` — if the build succeeds.

**Raises**
- `Error` — if `ISCC.exe` or the script file is missing.
- `BuildError` — if the build fails with a known error code.

---

## Functions

### `build(input_path, outfolder="", outfile="", extra_commands=[]) -> bool`
Convenience function for building without directly creating a `setup` instance.

**Parameters**
- `input_path` *(str or Path)* — Path to the `.iss` script file.
- `outfolder` *(str, optional)* — Output directory.
- `outfile` *(str, optional)* — Output filename.
- `extra_commands` *(list, optional)* — Additional CLI commands.

**Returns**
- `True` — if build succeeds.
- `None` — if build fails (exception suppressed).

---

## Example Usage

```python
from pyinno_setup import inno

# Basic build
if inno.build("setup.iss"):
    print("Build succeeded!")
else:
    print("Build failed!")

# Advanced: custom output and extra commands
builder = inno.setup(
    script="setup.iss",
    outfolder="dist",
    outfile="my_installer",
    extra_commands=["/Qp"]  # Quiet mode
)
builder.build()
```

---

## CLI Execution
You can also run `inno.py` directly:

```bash
python inno.py
```

By default, it will attempt to build `data/template.iss` into the `output` folder.

---

## Error Handling Example
```python
from pyinno_setup import inno

try:
    inno.build("bad_script.iss")
except inno.BuildError as e:
    print(f"Build failed: {e.message} (code: {e.value})")
```
