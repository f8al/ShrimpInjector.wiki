# Custom Templates

ShrimpInjector uses a template-based system for payload generation. You can override any built-in template with your own using the `--template` flag.

## Usage

```bash
shrimpinjector msbuild payload.exe --template ./my_custom_msbuild.csproj
shrimpinjector vbscript payload.exe --template ./my_vbs_template.vbs
```

## Built-in Templates

Templates are stored in `shrimpinjector/templates/`. Each payload type maps to one or more templates:

### C# LOLBin templates

| Template file | Payload type(s) |
|---------------|-----------------|
| `msbuild_payload.csproj` | `msbuild` (inline + staged) |
| `msbuild_listener.csproj` | `msbuild --listener` |
| `installutil_payload.cs` | `installutil` |
| `workflow_payload.cs` | `workflow` (C# source) |
| `workflow_payload.xoml` | `workflow` (XOML definition) |
| `workflow_input.xml` | `workflow` (input file) |
| `workflow_compiler.exe.config` | `workflow` (runtime config) |
| `regasm_payload.cs` | `regasm` |
| `regsvcs_payload.cs` | `regsvcs` |
| `csc_payload.cs` | `csc` |
| `csi_payload.csx` | `csi` |

### Script templates

| Template file | Payload type(s) |
|---------------|-----------------|
| `powershell_cradle.ps1` | `powershell`, `syncappvpub` |
| `vbscript_payload.vbs` | `vbscript`, `pcalua` |
| `vbscript_staged.vbs` | `vbscript --staged`, `hta --staged` |
| `hta_payload.hta` | `hta` |
| `vba_payload.bas` | `vba` |
| `vba_shellcode.bas` | `shellcode` |

### Scriptlet / XSL / INF / WSF templates

| Template file | Payload type(s) |
|---------------|-----------------|
| `regsvr32_payload.sct` | `regsvr32`, `cmstp` (scriptlet), `infdefaultinstall` (scriptlet), `rundll32` |
| `wmic_payload.xsl` | `wmic` |
| `wsf_payload.wsf` | `wsf` |
| `cmstp_payload.inf` | `cmstp` (INF file) |
| `infdefaultinstall_payload.inf` | `infdefaultinstall` (INF file) |

### Native DLL template

| Template file | Payload type(s) |
|---------------|-----------------|
| `native_dll_payload.cpp` | `control`, `msiexec`, `odbcconf`, `mavinject`, `te` |

## Placeholder Markers

Custom templates must use the same placeholder markers as the built-in templates. ShrimpInjector replaces these with actual values during generation:

### Core placeholders

| Placeholder | Replaced with | Used by |
|-------------|--------------|---------|
| `YOURPAYLOADHERE` | Encrypted payload (base64) | All encrypted types |
| `YOURKEYHERE` | Encryption key (base64) | All encrypted types |
| `YOURIVHERE` | AES IV (base64) | AES-mode types |

### Environmental keying placeholders

| Placeholder | Replaced with | Used by |
|-------------|--------------|---------|
| `YOURKEYINGHERE` | Keying property names (e.g., `hostname,domain`) | Keying-capable types |
| `YOURSALTHERE` | Keying salt (base64) | Keying-capable types |

### Staged delivery placeholders

| Placeholder | Replaced with | Used by |
|-------------|--------------|---------|
| `YOURSTAGEDURL` | Staged payload URL | `msbuild --staged` |

### Type/method placeholders

| Placeholder | Replaced with | Used by |
|-------------|--------------|---------|
| `YOURTYPEHERE` | Fully qualified type name | C# LOLBins |
| `YOURMETHODHERE` | Method name | C# LOLBins |

### Argument placeholders

| Placeholder | Replaced with | Used by |
|-------------|--------------|---------|
| `// YOURARGS` | C# `string[]` initializer lines | C# LOLBins |
| `YOURARGS` | VBS argument list | VBS family |
| `// YOURARGS_PUT` | Native `SafeArrayPutElement` lines | Native DLLs |

### INF placeholders

| Placeholder | Replaced with | Used by |
|-------------|--------------|---------|
| `YOURSCTPATHHERE` | Scriptlet filename | `cmstp`, `infdefaultinstall` INF files |

## Block Markers

Templates use block markers to conditionally include or exclude sections based on encryption mode and keying. The template engine uses `remove_block()` and `uncomment_block()` to process these.

### VBS/HTA/VBA block markers

```
' DECRYPT_AES_START / ' DECRYPT_AES_END       — AES decryption code
' DECRYPT_XOR_START / ' DECRYPT_XOR_END       — XOR decryption code (commented out by default)
' KEYING_START / ' KEYING_END                 — Environmental keying code
' STATICKEY_START / ' STATICKEY_END           — Static key code
' WAIT_START / ' WAIT_END                     — WaitForSingleObject (shellcode)
```

### Native DLL block markers

```
// DECRYPT_AES_START / // DECRYPT_AES_END
// DECRYPT_AES_IV / // DECRYPT_AES_IV_END
// DECRYPT_XOR_START / // DECRYPT_XOR_END
// DECRYPT_XOR_LOAD_START / // DECRYPT_XOR_LOAD_END
// DLLMAIN_EXECUTE_START / // DLLMAIN_EXECUTE_END
// YOURARGS_START / // YOURARGS_END
// YOURARGS_XOR_START / // YOURARGS_XOR_END
```

## Writing a Custom Template

1. Start by copying the closest built-in template from `shrimpinjector/templates/`
2. Modify the execution logic, structure, or wrapper as needed
3. Keep all placeholder markers that the payload type expects
4. Keep block markers if you need conditional AES/XOR/keying support
5. Test with `--template ./your_template`

```bash
# Copy and customize
cp shrimpinjector/templates/msbuild_payload.csproj my_msbuild.csproj
# Edit my_msbuild.csproj...
shrimpinjector msbuild payload.exe --template ./my_msbuild.csproj
```

---

**See also:** [[Architecture]], [[Payload-Types]], [[Encryption]]
