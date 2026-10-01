# Contributing

## Development Setup

```bash
git clone https://github.com/f8al/ShrimpInjector.git
cd ShrimpInjector
pip install -e '.[aes]'
```

For full compilation testing, also install:
```bash
brew install mono mingw-w64    # macOS
```

## Running Tests

```bash
pytest tests/ -v
```

The test suite in `tests/test_payloads.py` uses a small dummy assembly (generated at test time) to exercise payload generation across all types, encryption modes, and option combinations.

## Project Layout

See [[Architecture]] for a complete breakdown of the codebase. The key files:

| File | Role |
|------|------|
| `shrimpinjector/cli.py` | Argument parsing and CLI entry point |
| `shrimpinjector/crypto.py` | Encryption primitives |
| `shrimpinjector/engine.py` | Template loading, placeholder injection, XOR patching |
| `shrimpinjector/payloads.py` | All 26 builder functions and the payload registries |
| `shrimpinjector/templates/` | Built-in template files |

## Adding a New Payload Type

### 1. Create the template

Add a new template file in `shrimpinjector/templates/`. Use an existing template as a starting point — pick the one closest to your new type:

- C# LOLBin → start from `installutil_payload.cs`
- VBScript-based → start from `vbscript_payload.vbs`
- Native DLL → start from `native_dll_payload.cpp`

Include the standard [[Custom-Templates#placeholder-markers|placeholder markers]] (`YOURPAYLOADHERE`, `YOURKEYHERE`, etc.) and block markers for AES/XOR conditional sections.

### 2. Write the builder function

Add a `build_<type>(args, assembly_args)` function in `payloads.py`. Most builders delegate to a shared function:

```python
def build_mytype(args, assembly_args):
    output_path = _build_vbs_family(
        args, assembly_args,
        template_file="mytype_payload.vbs",
        output_file="payload_ready.vbs",
    )
    print(f"[*] On target:", file=sys.stderr)
    print(f"    mybin.exe {os.path.basename(output_path)}", file=sys.stderr)
```

Available shared builders:
- `_build_csharp()` — C# LOLBins
- `_build_ps_family()` — PowerShell family
- `_build_vbs_family()` — VBScript / scriptlet / XSL family
- `_build_native_dll()` — Native C++ DLLs

### 3. Register the type

Add entries to both registries at the bottom of `payloads.py`:

```python
PAYLOAD_BUILDERS = {
    ...
    "mytype": build_mytype,
}

PAYLOAD_DESCRIPTIONS = {
    ...
    "mytype": "My new payload type (.vbs) — description of LOLBin and technique",
}
```

### 4. Add the CLI subparser

In `cli.py:build_parser()`, add a subparser with the appropriate argument groups:

```python
# --- mytype ---
p = subparsers.add_parser("mytype", help=PAYLOAD_DESCRIPTIONS["mytype"])
p.add_argument("assembly", help=".NET assembly")
_add_common_args(p)
_add_keying_args(p)       # if keying is supported
_add_type_method_args(p)  # if type/method targeting is supported
_add_compile_arg(p)       # if compilation is supported
```

### 5. Add tests

Add test cases in `tests/test_payloads.py` covering:
- AES mode (default)
- XOR mode
- Environmental keying (if supported)
- Assembly arguments
- Output file creation

### 6. Update documentation

- Add the type to [[Payload-Types]] with its description, execution command, and supported options
- Update the feature support matrix
- Add the template to [[Custom-Templates]]
- Update the builder families section in [[Architecture]]

## Code Style

- Python 3.8+ compatible
- Follow the existing patterns in `payloads.py` — builders are straightforward and repetitive by design
- All user-facing output goes to `stderr` (the payload itself goes to `stdout` or a file)
- Use `[*]` for info, `[+]` for success, `[-]` for errors in stderr output

---

**See also:** [[Architecture]], [[Custom-Templates]]
