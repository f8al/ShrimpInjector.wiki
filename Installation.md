# Installation

## Prerequisites

- **Python 3.8+** — ShrimpInjector is a pure-Python CLI tool
- **pip** — for package installation

### Optional (for compilation features)

- **Mono** — required for `--compile` on C# payload types (`installutil`, `regasm`, `regsvcs`, `csc`)
- **MinGW-w64** — required for `--compile` on native DLL payload types (`control`, `msiexec`, `odbcconf`, `mavinject`, `te`)

## Basic Install

```bash
git clone https://github.com/f8al/ShrimpInjector.git
cd ShrimpInjector
pip install -e .
```

This installs ShrimpInjector with XOR encryption support (no external dependencies). The `shrimpinjector` command is immediately available.

## AES Encryption Support

AES-256-CBC encryption requires the `cryptography` package. Install it with the `aes` extra:

```bash
pip install -e '.[aes]'
```

If you try to use AES mode without the package installed, ShrimpInjector will print an error message and suggest installing it or using `-e xor` instead.

> **Note:** XOR encryption works out of the box with zero dependencies. Use `-e xor` on any payload type to avoid installing `cryptography`.

## Installing Mono (C# Compilation)

Several C# payload types support auto-compilation to DLL or EXE via the `--compile` flag. This requires Mono's `mcs` compiler and (for RegSvcs strong naming) the `sn` tool.

**macOS:**
```bash
brew install mono
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt install mono-complete
```

**Verify:**
```bash
mcs --version
sn -h
```

Compilation is optional — without `--compile`, ShrimpInjector outputs `.cs` source files that can be compiled on the target or on any Windows machine with the .NET SDK.

## Installing MinGW-w64 (Native DLL Compilation)

The native DLL payload types (`control`, `msiexec`, `odbcconf`, `mavinject`, `te`) produce C++ source that must be cross-compiled with MinGW-w64's `x86_64-w64-mingw32-g++`.

**macOS:**
```bash
brew install mingw-w64
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt install g++-mingw-w64-x86-64
```

**Verify:**
```bash
x86_64-w64-mingw32-g++ --version
```

Without `--compile`, ShrimpInjector outputs `.cpp` source files with a manual compile command printed to stderr.

## Verifying Installation

```bash
# Check version
shrimpinjector --version

# List all available payload types
shrimpinjector list
```

A successful `list` command prints all 26 payload types with descriptions. If the banner and payload list appear, the installation is working.

## Uninstalling

```bash
pip uninstall shrimpinjector
```

---

**Next:** [[Payload-Types]] — overview of all 26 payload types and their execution methods.
