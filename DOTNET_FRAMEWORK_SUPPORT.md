# .NET Framework support

This fork of [Samsung/netcoredbg](https://github.com/Samsung/netcoredbg) can also debug .NET Framework programs on Windows. Support for .NET Core and .NET 5+ comes from the original project.

## What is supported

| | CLR 2.0 (.NET Framework 2.0 to 3.5) | CLR 4.0 (.NET Framework 4.x) |
|---|---|---|
| Attach to a running program | Yes | Yes |
| Launch a program | Yes | Yes |

This was checked with small console programs, in 64-bit and in 32-bit. In each case a breakpoint was hit, and the stack trace, local variables, expression evaluation and stepping worked. After detaching, the program kept running. Stop on entry was checked for attach and for launch.

## How it works

- **Finding the runtime.** For attach, the debugger looks at the modules loaded in the target. `clr.dll` or `mscorwks.dll` means .NET Framework, and `coreclr.dll` means .NET Core or .NET 5+. For launch, it reads the header of the executable, and Windows chooses CLR 2.0 or 4.0 from the executable and its `.config` file.
- **Getting the debugging interface.** For .NET Framework, `ICorDebug` comes from `mscoree.dll` through `ICLRMetaHost`, instead of from `dbgshim.dll`. The code is in `src/debugger/desktopclr.cpp`.
- **CLR 2.0 differences.** CLR 2.0 needs COM to be initialised first, an explicit attach to each application domain, and an older way of walking the stack.
- **Symbols and expressions.** The helper library `ManagedPart.dll` runs on a .NET (CoreCLR) runtime inside the debugger, also when the target is a .NET Framework program. Windows PDB files are converted to Portable PDB in memory.

The runtime discovery code is compiled on Windows only.

## Requirements

- Windows.
- A debugger build with the same bitness as the target: 64-bit for 64-bit programs, 32-bit for 32-bit programs.
- An installed .NET runtime of that same bitness, for symbols and expression evaluation. The debugger uses `coreclr.dll` next to `netcoredbg.exe` if there is one, and otherwise looks in `dotnet\shared\Microsoft.NETCore.App` under Program Files.
- PDB files for the code you want to debug.

## Building

You need Visual Studio 2022 with C++ and C#, CMake, the .NET 10 SDK, and the .NET Framework SDK that provides `metahost.h` and `mscoree.lib`. The default location for that SDK is `C:/Program Files (x86)/Windows Kits/NETFXSDK/4.8`. To use another one, set the environment variable `NETFXSDK_DIR` before the first configuration.

64-bit:

```
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX="%cd%\bin"
cmake --build build --config Release --target install
```

32-bit:

```
cmake -S . -B build-x86 -G "Visual Studio 17 2022" -A Win32 -DCLR_CMAKE_HOST_ARCH=x86 -DCMAKE_INSTALL_PREFIX="%cd%\bin-x86"
cmake --build build-x86 --config Release --target install
```

The configuration step prints `Desktop CLR support enabled` when it has found the .NET Framework SDK. The other options are described in the [README](README.md).

## Known limits

- `Microsoft.DiaSymReader.Converter` is pinned to version 1.1.0-beta2-26153-02. Version 1.1.0-beta2-26572-01 needs .NET 10, and with it Windows PDB files cannot be read when the helper library runs on .NET 6 to 9.
- Stop on entry for attach pauses the program about one second after attaching, not at a fixed place in the code.
- There are no automated tests for .NET Framework targets in the test suite.
