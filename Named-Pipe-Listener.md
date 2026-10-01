# Named Pipe Listener

The named pipe listener generates an MSBuild task that listens on a named pipe for AES-encrypted .NET assemblies. This creates a persistent execution primitive — send different tools through the same pipe without touching disk.

## Usage

```bash
shrimpinjector msbuild --listener pipe=myloader
```

This generates a `.csproj` file using the `msbuild_listener.csproj` template. The tool prints the AES key, IV, and a sample command for sending assemblies through the pipe.

## How It Works

1. The generated MSBuild task creates a named pipe server (`\\.\pipe\myloader`)
2. It listens for incoming connections in a loop
3. When a client connects, it reads AES-encrypted assembly bytes from the pipe
4. The assembly is decrypted using the embedded key/IV
5. The decrypted assembly is loaded reflectively and executed in memory
6. The listener returns to waiting for the next connection

## On Target

Start the listener:
```
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe listener.csproj
```

The listener runs persistently until killed, accepting multiple assemblies over time.

## Sending Assemblies

To send an assembly through the pipe, encrypt it with the printed key/IV and write it to the named pipe. The tool prints a sample command when generating the listener.

## Use Cases

- **Persistent execution channel** — start the listener once, send different tools through it over time
- **Tool switching** — run Seatbelt, then Rubeus, then SharpHound through the same pipe without new payload drops
- **Reduced disk artifacts** — only the listener `.csproj` touches disk; all subsequent tools are delivered through the pipe

## Template

Uses `msbuild_listener.csproj` from the templates directory. Can be overridden with `--template`.

---

**See also:** [[Payload-Types]], [[Encryption]]
