# ShrimpInjector Wiki

**ShrimpInjector** is a unified, msfvenom-style command-line tool for building .NET assembly and shellcode payloads using Windows LOLBins (Living Off the Land Binaries). It consolidates 26 payload generation scripts into a single tool with consistent syntax, encryption, and environmental keying across all payload types.

## Features

- **26 payload types** — C# LOLBins, PowerShell, VBScript, HTA, VBA macros, COM scriptlets, XSL transforms, INF installers, Windows Script Files, native DLL LOLBins, DLL injection, file transfer encoding, and raw shellcode
- **AES-256-CBC encryption** — random or user-supplied keys with PKCS7 padding
- **XOR encryption** — lightweight, zero-dependency alternative
- **Environmental keying** — derive the AES key from target host properties (hostname, domain, user, MachineGUID) so the payload only decrypts on the intended machine
- **Staged delivery** — lightweight dropper fetches the encrypted payload from a URL at runtime
- **Named pipe listener** — persistent MSBuild task that receives and executes assemblies over a named pipe
- **Assembly argument passthrough** — forward arguments to the loaded .NET assembly at runtime
- **Type/method targeting** — invoke a specific class and method instead of the assembly's entry point
- **Auto-compilation** — compile C# output to DLL/EXE with Mono, or native C++ to DLL with MinGW
- **Custom templates** — override any built-in template with your own

## Quick Start

```bash
# Install
git clone https://github.com/f8al/ShrimpInjector.git
cd ShrimpInjector
pip install -e '.[aes]'

# List all payload types
shrimpinjector list

# Generate an MSBuild payload with AES encryption (default)
shrimpinjector msbuild payload.exe -o evil.csproj

# Generate an InstallUtil payload with XOR encryption
shrimpinjector installutil payload.exe -e xor -o payload.cs
```

See [[Installation]] for full setup instructions including optional compilers.

## Wiki Contents

| Page | Description |
|------|-------------|
| [[Installation]] | Prerequisites, install steps, optional compilers |
| [[Payload-Types]] | All 26 payload types — categories, LOLBins, output formats, and target execution commands |
| [[Encryption]] | AES-256-CBC and XOR encryption modes, custom keys, and how encryption is applied |
| [[Environmental-Keying]] | Deriving AES keys from target host properties for sandbox-resistant payloads |
| [[Staged-Delivery]] | Lightweight droppers that fetch encrypted payloads from a URL at runtime |
| [[Named-Pipe-Listener]] | Persistent MSBuild task for receiving assemblies over a named pipe |
| [[Assembly-Arguments]] | Passing runtime arguments through to the loaded .NET assembly |
| [[Type-Method-Targeting]] | Invoking a specific class and method instead of the entry point |
| [[Compilation]] | Auto-compiling C# with Mono and native C++ with MinGW |
| [[Custom-Templates]] | Overriding built-in templates with your own |
| [[Architecture]] | Codebase structure, template engine, payload pipeline internals |
| [[Contributing]] | Development setup, running tests, adding new payload types |
