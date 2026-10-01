# Assembly Arguments

ShrimpInjector can forward arguments to the loaded .NET assembly at runtime using the `--` separator. Everything after `--` is passed to the assembly's entry point.

## Usage

```bash
# Seatbelt with group and full output
shrimpinjector msbuild Seatbelt.exe -- -group=all --full

# Rubeus with kerberoast action
shrimpinjector installutil Rubeus.exe -- kerberoast /outfile:hashes.txt

# SharpHound with collection methods
shrimpinjector msbuild SharpHound.exe -- --CollectionMethods All --Domain corp.local

# Multiple arguments
shrimpinjector powershell payload.exe -- arg1 arg2 "arg with spaces"
```

## How Arguments Are Passed

Arguments are serialized differently depending on the payload family:

### C# LOLBin payloads

Arguments are embedded as a `string[]` initializer:

```csharp
string[] args = new string[] {
    "-group=all",
    "--full",
};
```

The `_csharp_args()` function handles escaping backslashes and double quotes.

### PowerShell payloads

Arguments are embedded as a comma-separated string:

```powershell
$args = @("-group=all","--full")
```

### VBScript / HTA / VBA payloads

Arguments are embedded as a VBScript `Array()` call:

```vbscript
Assembly.EntryPoint.Invoke($Null, Array("-group=all", "--full"))
```

### Native DLL payloads

Arguments are embedded as `SAFEARRAY` elements via `SafeArrayPutElement`:

```cpp
SAFEARRAYBOUND ab = { 2, 0 };
SAFEARRAY* psaArgs = SafeArrayCreate(VT_BSTR, 1, &ab);
{ long idx = 0; BSTR b = SysAllocString(L"-group=all"); SafeArrayPutElement(psaArgs, &idx, b); SysFreeString(b); }
{ long idx = 1; BSTR b = SysAllocString(L"--full"); SafeArrayPutElement(psaArgs, &idx, b); SysFreeString(b); }
```

### No arguments (default)

When no `--` separator is present, no arguments are passed. The argument placeholder is removed from the template:
- C#: `// YOURARGS` line is deleted
- VBS: `Array(YOURARGS)` becomes `Array()`

## Supported Payload Types

Assembly arguments work with all payload types **except** `shellcode` and `certutil`:
- ✅ All C# LOLBins
- ✅ All script-based payloads
- ✅ All scriptlet / XSL / INF payloads
- ✅ WSF
- ✅ All native DLL payloads
- ❌ Shellcode (takes raw shellcode, not .NET assemblies)
- ❌ Certutil (encoding utility only)

---

**See also:** [[Type-Method-Targeting]], [[Payload-Types]]
