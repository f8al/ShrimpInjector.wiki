# Encryption

ShrimpInjector supports two encryption modes for protecting payloads at rest: **AES-256-CBC** (default) and **XOR**. Both encrypt the input assembly before embedding it in the output template.

## AES-256-CBC (Default)

All payload types (except shellcode and certutil) default to AES-256-CBC encryption with PKCS7 padding.

```bash
# Random key + IV (printed to stderr)
shrimpinjector msbuild payload.exe

# Custom key (64 hex chars = 32 bytes)
shrimpinjector msbuild payload.exe --key 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef

# Custom key and IV (IV: 32 hex chars = 16 bytes)
shrimpinjector msbuild payload.exe --key <64-hex> --iv <32-hex>
```

### How it works

1. A random 32-byte key and 16-byte IV are generated (or user-supplied via `--key` / `--iv`)
2. The input assembly is padded with PKCS7 (128-bit block size)
3. A `Cipher(AES, CBC)` encrypts the padded data
4. The ciphertext is base64-encoded and injected into the template
5. The key and IV are also base64-encoded and embedded in the output

### Dependencies

AES requires the Python `cryptography` package:

```bash
pip install -e '.[aes]'
```

If the package is missing and AES mode is selected, ShrimpInjector prints an error and suggests using `-e xor` instead.

### Key output

When generating a payload, the key and IV are printed to stderr:

```
[*] Mode: AES-256-CBC
[*] AES key: 0123456789abcdef...
[*] AES IV:  fedcba9876543210...
```

Save these if you need to decrypt the payload later or verify it.

---

## XOR Encryption

A simpler encryption option with **no external dependencies**.

```bash
# XOR with random 16-byte key
shrimpinjector installutil payload.exe -e xor

# XOR with custom key
shrimpinjector installutil payload.exe -e xor --key aabbccdd
```

### How it works

1. A random 16-byte key is generated (or user-supplied via `--key`)
2. Each byte of the input is XORed with the corresponding byte of the key (cycling)
3. The result is base64-encoded and injected into the template
4. The key is base64-encoded and embedded in the output

XOR encryption produces output the same size as the input (no padding). The decryption code on target is minimal — a simple byte-by-byte XOR loop with no library dependencies.

### Constraints

- **Cannot combine with `--keying`** — environmental keying requires AES
- **Cannot combine with `--staged`** — staged delivery requires AES (except VBScript staged which does support XOR)

---

## Shellcode XOR

The `shellcode` payload type has its **own separate XOR system** that does not use the standard `-e` flag:

```bash
# No encryption
shrimpinjector shellcode payload.bin

# XOR encryption
shrimpinjector shellcode payload.bin -x

# XOR with custom key
shrimpinjector shellcode payload.bin -x --xor-key aabbccdd
```

The shellcode type does not support AES encryption at all.

---

## Encryption Pipeline

The encryption pipeline in the codebase follows this flow:

```
Input file → read bytes → _encrypt() → base64 encode → inject into template
```

The `_encrypt()` function in `payloads.py` handles all three paths:

1. **XOR mode** (`-e xor`): calls `xor_encrypt()` from `crypto.py`
2. **AES + keying** (`--keying`): calls `derive_key()` then `aes_encrypt()`
3. **AES standard** (default): calls `generate_key()` + `generate_iv()` then `aes_encrypt()`

See [[Environmental-Keying]] for details on the keying path.

---

## Template Patching for XOR

When XOR mode is selected, the template engine patches the output to replace AES decryption code with XOR decryption code. This uses four different strategies depending on the payload family:

| Strategy | Function | Payload families |
|----------|----------|-----------------|
| A | `patch_csharp_for_xor()` | C# LOLBins (msbuild, installutil, regasm, etc.) |
| B | `patch_powershell_for_xor()` | PowerShell (powershell, syncappvpub) |
| C | `patch_vbs_for_xor()` | VBS family (vbscript, hta, vba, regsvr32, wmic, wsf, etc.) |
| D | `patch_shellcode_for_xor()` | Shellcode VBA runner |

Each strategy removes the AES decryption method/block and replaces it with the equivalent XOR loop, and removes unnecessary variables (IV, salt, keying spec).

See [[Architecture]] for implementation details.

---

**See also:** [[Environmental-Keying]], [[Payload-Types]], [[Architecture]]
