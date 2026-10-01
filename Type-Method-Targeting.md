# Type/Method Targeting

By default, ShrimpInjector invokes the loaded assembly's `Main` entry point. Use `--type` and `--method` to target a specific class and method instead.

## Usage

```bash
shrimpinjector msbuild payload.dll --type MyNamespace.MyClass --method Execute
shrimpinjector installutil payload.dll --type Ops.Loader --method Run
```

**Both flags must be specified together.** Using `--type` without `--method` (or vice versa) produces an error.

## How It Works

When `--type` and `--method` are specified:
- The template placeholders `YOURTYPEHERE` and `YOURMETHODHERE` are populated
- On target, the payload uses `Assembly.GetType(typeName).GetMethod(methodName).Invoke()` instead of `Assembly.EntryPoint.Invoke()`

When neither is specified:
- The placeholders are set to empty strings
- The payload uses the assembly's default entry point

## When to Use

- **DLL assemblies without an entry point** — DLLs don't have a `Main()`, so you must specify the type and method
- **Libraries with multiple tools** — target a specific class when the assembly contains multiple capabilities
- **Custom entry points** — invoke a method that takes different parameters than `Main(string[] args)`

## Supported Payload Types

Type/method targeting is supported only by the **C# LOLBin** payload family:

- ✅ `msbuild`
- ✅ `installutil`
- ✅ `workflow`
- ✅ `regasm`
- ✅ `regsvcs`
- ✅ `csc`
- ✅ `csi`

Other payload types (scripts, scriptlets, native DLLs) always use the assembly's entry point and do not support `--type`/`--method`.

---

**See also:** [[Assembly-Arguments]], [[Payload-Types]]
