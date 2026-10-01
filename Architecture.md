# Architecture

This page documents ShrimpInjector's codebase structure, payload generation pipeline, and internal design patterns.

## Project Structure

```
shrimpinjector/
├── pyproject.toml              # Package config, entry point, optional deps
├── LICENSE                     # MIT license
├── README.md                   # User-facing documentation
├── shrimpinjector/
│   ├── __init__.py             # Version string (__version__)
│   ├── __main__.py             # python -m shrimpinjector entry point
│   ├── cli.py                  # Argument parsing, banner, main()
│   ├── crypto.py               # Encryption functions
│   ├── engine.py               # Template engine and patching
│   ├── payloads.py             # All 26 payload builders + registries
│   └── templates/              # 23 built-in template files
│       ├── msbuild_payload.csproj
│       ├── msbuild_listener.csproj
│       ├── installutil_payload.cs
│       ├── regasm_payload.cs
│       ├── regsvcs_payload.cs
│       ├── csc_payload.cs
│       ├── csi_payload.csx
│       ├── powershell_cradle.ps1
│       ├── vbscript_payload.vbs
│       ├── vbscript_staged.vbs
│       ├── hta_payload.hta
│       ├── vba_payload.bas
│       ├── vba_shellcode.bas
│       ├── regsvr32_payload.sct
│       ├── wmic_payload.xsl
│       ├── wsf_payload.wsf
│       ├── cmstp_payload.inf
│       ├── infdefaultinstall_payload.inf
│       ├── native_dll_payload.cpp
│       ├── workflow_payload.cs
│       ├── workflow_payload.xoml
│       ├── workflow_input.xml
│       └── workflow_compiler.exe.config
└── tests/
    └── test_payloads.py        # Test suite
```

## Module Responsibilities

### `cli.py` — Command-Line Interface

- `print_banner()` — colorized ASCII art banner
- `list_payloads()` — prints all payload types with descriptions
- `build_parser()` — constructs argparse with subcommands for each payload type
- `main()` — entry point: parses args, extracts assembly args (after `--`), dispatches to builder

The parser uses subparsers, one per payload type. Common argument groups are added via helper functions: `_add_common_args()`, `_add_keying_args()`, `_add_type_method_args()`, `_add_compile_arg()`.

### `crypto.py` — Encryption

| Function | Purpose |
|----------|---------|
| `xor_encrypt(data, key)` | Byte-by-byte XOR with cycling key |
| `aes_encrypt(data, key, iv)` | AES-256-CBC with PKCS7 padding |
| `parse_keying(spec)` | Parses `hostname=X,domain=Y` into dict |
| `derive_key(salt, keying)` | SHA-256(salt + sorted keying pairs) → 32-byte key |
| `generate_key(encryption, key_hex)` | Random or user-supplied key (32B for AES, 16B for XOR) |
| `generate_iv(iv_hex)` | Random or user-supplied 16-byte IV |

`KEYING_PROPERTIES` defines the valid property names: `hostname`, `domain`, `user`, `machineguid`.

### `engine.py` — Template Engine

| Function | Purpose |
|----------|---------|
| `load_template(path)` | Read template file |
| `get_template_path(name, custom)` | Resolve built-in or custom template path |
| `inject_placeholders(template, replacements)` | String replacement for placeholder markers |
| `enforce_ascii(content)` | Strip non-ASCII characters (for MSBuild XML) |
| `remove_block(template, start, end)` | Remove lines between block markers (inclusive) |
| `uncomment_block(template, start, end)` | Uncomment VBS lines between markers (`' ` prefix) |
| `uncomment_csharp_block(template, start, end)` | Uncomment C#/C++ lines between markers (`// ` prefix) |
| `build_vba_chunks(b64)` | Split base64 into 800-char VBA string concatenation lines |
| `patch_csharp_for_xor(template, ...)` | Strategy A: C# AES→XOR patching |
| `patch_powershell_for_xor(template)` | Strategy B: PowerShell AES→XOR patching |
| `patch_vbs_for_xor(template)` | Strategy C: VBS/HTA/VBA AES→XOR patching |
| `patch_shellcode_for_xor(template, key_b64)` | Strategy D: Shellcode VBA XOR injection |
| `remove_wait_block(template)` | Remove WaitForSingleObject block (shellcode `--no-wait`) |

### `payloads.py` — Payload Builders

Contains all 26 builder functions and two registries:

- `PAYLOAD_BUILDERS` — maps type name → builder function
- `PAYLOAD_DESCRIPTIONS` — maps type name → human-readable description

Also contains shared helpers:
- `_encrypt(data, args)` — unified encryption dispatcher
- `_read_input(path)` — reads input file, prints size
- `_validate_keying(args)` / `_validate_type_method(args)` — constraint checks
- `_csharp_args()` / `_vbs_args()` / `_ps_args()` / `_native_args()` — format assembly arguments
- `_compile_cs()` / `_compile_cs_strong()` / `_compile_native_dll()` — compilation helpers

---

## Payload Generation Pipeline

Every payload follows this pipeline:

```
┌─────────────┐     ┌──────────┐     ┌────────────┐     ┌───────────────┐
│ Parse CLI   │────▶│ Read     │────▶│ Encrypt    │────▶│ Load template │
│ args        │     │ input    │     │ (AES/XOR)  │     │ (built-in or  │
│             │     │ file     │     │            │     │  custom)      │
└─────────────┘     └──────────┘     └────────────┘     └───────┬───────┘
                                                                │
                    ┌──────────┐     ┌────────────┐     ┌───────▼───────┐
                    │ Write    │◀────│ Replace    │◀────│ Patch for     │
                    │ output   │     │ placeholds │     │ encryption    │
                    │ file     │     │            │     │ mode          │
                    └────┬─────┘     └────────────┘     └───────────────┘
                         │
                    ┌────▼─────┐
                    │ Compile  │  (optional)
                    │ (Mono /  │
                    │  MinGW)  │
                    └──────────┘
```

### Step by step

1. **CLI parsing** — `cli.py:main()` parses arguments, extracts assembly args, looks up builder in `PAYLOAD_BUILDERS`
2. **Input reading** — `_read_input()` reads the assembly/shellcode bytes
3. **Encryption** — `_encrypt()` dispatches to XOR, AES+keying, or plain AES
4. **Template loading** — `get_template_path()` + `load_template()` resolves and reads the template
5. **XOR patching** — if `-e xor`, the appropriate `patch_*_for_xor()` strategy replaces AES code with XOR code
6. **Placeholder injection** — `inject_placeholders()` replaces markers with encrypted payload, key, IV, etc.
7. **Block removal** — `remove_block()` removes conditional sections not needed for the selected mode
8. **Output** — file written to disk
9. **Compilation** — if `--compile`, calls `_compile_cs()`, `_compile_cs_strong()`, or `_compile_native_dll()`

---

## Builder Families

Most builders delegate to one of four shared builder functions:

### `_build_csharp()` — C# LOLBins

Used by: `msbuild`, `installutil`, `workflow`, `regasm`, `regsvcs`, `csc`

Handles: encryption, keying, type/method targeting, assembly arguments, ASCII enforcement (MSBuild), XOR patching via Strategy A.

### `_build_ps_family()` — PowerShell

Used by: `powershell`, `syncappvpub`

Handles: encryption, keying, assembly arguments, XOR patching via Strategy B.

### `_build_vbs_family()` — VBScript and derivatives

Used by: `vbscript`, `hta`, `vba`, `regsvr32`, `wmic`, `wsf`, `pcalua`, and the scriptlet half of `cmstp`, `infdefaultinstall`, `rundll32`

Handles: encryption, keying, assembly arguments, XOR patching via Strategy C.

### `_build_native_dll()` — Native C++ DLLs

Used by: `control`, `msiexec`, `odbcconf`, `mavinject`, `te`

Handles: encryption, assembly arguments, XOR patching via block markers, optional MinGW compilation. The `mavinject` and `te` builders additionally uncomment the `DllMain` execute block.

### Standalone builders

- `build_shellcode()` — unique pipeline: base64 chunking for VBA, separate XOR system (Strategy D)
- `build_certutil()` — simple base64 encoding with certificate headers, no encryption
- `build_csi()` — inline C# with XOR/AES support but unique template handling

---

## XOR Patching Strategies

Templates default to AES decryption. When `-e xor` is selected, the template engine patches the output:

### Strategy A — C# (`patch_csharp_for_xor`)

1. Replaces the `AesDecrypt()` method body with `XorDecrypt()` (byte-by-byte XOR loop)
2. Removes IV, keying, and salt variable declarations
3. Removes the `DeriveKey()` method
4. Removes `using System.Security.Cryptography` and `using System.Text`
5. Simplifies the decryption call site: replaces the AES keying/decrypt/catch block with a direct XOR call
6. For MSBuild: also removes staged URL variable and `FetchPayload()` method

### Strategy B — PowerShell (`patch_powershell_for_xor`)

1. Removes the `# DECRYPT_AES_START / # DECRYPT_AES_END` block
2. Injects an inline XOR loop that decrypts `$enc` with `$keyBytes`

### Strategy C — VBS/HTA/VBA (`patch_vbs_for_xor`)

1. Removes the `' DECRYPT_AES_START / ' DECRYPT_AES_END` block
2. Uncomments the `' DECRYPT_XOR_START / ' DECRYPT_XOR_END` block (the XOR code is present but commented out in templates)

### Strategy D — Shellcode (`patch_shellcode_for_xor`)

1. Injects a VBA XOR decode block using `MSXML2.DOMDocument` for base64 key decoding
2. Inserts the XOR loop before the `' ALLOC_START` marker
3. The key is embedded as base64 in the injected block

---

## Adding a New Payload Type

To add a new payload type:

1. **Create a template** in `shrimpinjector/templates/`
2. **Write a builder function** in `payloads.py` (use one of the `_build_*` families if applicable)
3. **Register it** in `PAYLOAD_BUILDERS` and `PAYLOAD_DESCRIPTIONS`
4. **Add a subparser** in `cli.py:build_parser()`
5. **Add tests** in `tests/test_payloads.py`

---

**See also:** [[Custom-Templates]], [[Encryption]], [[Payload-Types]]
