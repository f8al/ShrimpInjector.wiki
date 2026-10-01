# Compilation

ShrimpInjector can optionally compile generated source files into ready-to-use binaries using the `--compile` flag. Two compiler toolchains are supported: **Mono** for C# payloads and **MinGW-w64** for native C++ DLLs.

## C# Compilation with Mono

### Supported types

| Type | Output | Target |
|------|--------|--------|
| `installutil` | `.cs` → `.dll` | library |
| `regasm` | `.cs` → `.dll` | library |
| `regsvcs` | `.cs` → `.dll` | library (strong-named) |
| `csc` | `.cs` → `.exe` | exe |

### Usage

```bash
# Compile InstallUtil to DLL
shrimpinjector installutil payload.exe --compile

# Compile csc to EXE
shrimpinjector csc payload.exe --compile

# RegSvcs with auto-generated .snk keypair
shrimpinjector regsvcs payload.exe --compile

# RegSvcs with existing keypair
shrimpinjector regsvcs payload.exe --compile --keyfile existing.snk
```

### How it works

1. ShrimpInjector generates the `.cs` source file as usual
2. Calls `mcs` (Mono C# compiler) with appropriate flags:
   - `mcs -target:library payload.cs` → produces `.dll`
   - `mcs -target:exe payload.cs` → produces `.exe`
3. For `regsvcs`: adds `-r:System.EnterpriseServices -keyfile:payload.snk`

### RegSvcs strong naming

RegSvcs requires a strong-named assembly. ShrimpInjector handles this automatically:

1. If no `--keyfile` is provided, generates a new `.snk` keypair using `sn -k`
2. Compiles with `-keyfile:<snk>` to sign the assembly
3. If `--keyfile` is provided, uses that existing keypair

### Prerequisites

```bash
# macOS
brew install mono

# Linux (Debian/Ubuntu)
sudo apt install mono-complete

# Verify
mcs --version
sn -h        # needed only for regsvcs
```

---

## Native DLL Compilation with MinGW-w64

### Supported types

| Type | Output | Extension |
|------|--------|-----------|
| `control` | `.cpp` → `.cpl` | Control Panel applet |
| `msiexec` | `.cpp` → `.dll` | Standard DLL |
| `odbcconf` | `.cpp` → `.dll` | Standard DLL |
| `mavinject` | `.cpp` → `.dll` | Standard DLL |
| `te` | `.cpp` → `.dll` | Standard DLL |

### Usage

```bash
# Auto-compile control panel applet
shrimpinjector control payload.exe --compile

# Auto-compile msiexec DLL
shrimpinjector msiexec payload.exe --compile

# Auto-compile with custom output path
shrimpinjector odbcconf payload.exe --compile -o custom.cpp
```

### How it works

ShrimpInjector calls `x86_64-w64-mingw32-g++` with these flags:

```bash
x86_64-w64-mingw32-g++ -shared -o output.dll input.cpp -loleaut32 -lole32 -static-libgcc -static-libstdc++ -s
```

| Flag | Purpose |
|------|---------|
| `-shared` | Build a shared library (DLL) |
| `-loleaut32 -lole32` | Link OLE/COM automation libraries (needed for CLR hosting) |
| `-static-libgcc -static-libstdc++` | Static link C++ runtime (no runtime DLL dependencies on target) |
| `-s` | Strip symbols |

### Prerequisites

```bash
# macOS
brew install mingw-w64

# Linux (Debian/Ubuntu)
sudo apt install g++-mingw-w64-x86-64

# Verify
x86_64-w64-mingw32-g++ --version
```

---

## Manual Compilation

When `--compile` is not used, ShrimpInjector outputs source files and prints the compilation command to stderr. You can compile manually on any machine with the appropriate toolchain.

### C# manual compilation

```bash
# InstallUtil / RegAsm — compile to DLL
mcs -target:library payload_ready.cs

# csc — compile to EXE
mcs -target:exe payload_ready.cs

# RegSvcs — compile with strong name
sn -k payload.snk
mcs -target:library -r:System.EnterpriseServices -keyfile:payload.snk payload_ready.cs
```

### Native DLL manual compilation

```bash
# Control panel applet (.cpl)
x86_64-w64-mingw32-g++ -shared -o payload.cpl payload_ready.cpp -loleaut32 -lole32 -static-libgcc -static-libstdc++ -s

# Standard DLL (msiexec, odbcconf, mavinject, te)
x86_64-w64-mingw32-g++ -shared -o payload.dll payload_ready.cpp -loleaut32 -lole32 -static-libgcc -static-libstdc++ -s
```

---

**See also:** [[Payload-Types]], [[Installation]]
