# Building (Windows)

This page documents typical build steps on Windows (Visual Studio / MSVC).

1. Open an elevated Developer PowerShell or use Visual Studio Developer Command Prompt.

2. Configure:
```powershell

cmake -S . -B build -A x64 -DCMAKE_BUILD_TYPE=Release
```

3. Build:
```powershell
cmake --build build --config Release
```
### Open in Visual Studio:
- If you prefer the IDE, open the generated solution: build\sfmlTemplate.sln.

### Common options:

- To build Debug: use `-DCMAKE_BUILD_TYPE=Debug` and `--config Debug`.
- To change the generator explicitly: `-G "Ninja"` (ensure ninja is installed).

### Troubleshooting:
- If dependencies or compilers are missing, install Visual Studio C++ workload or required Windows SDK.
- If an asset is missing at runtime, confirm `assets/` exists in the executable's folder - CMake copies it automatically at build-time.