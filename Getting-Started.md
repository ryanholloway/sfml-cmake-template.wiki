# Getting Started

Prerequisites (Windows):
- Visual Studio 2022 or later with C++ workload, or another supported MSVC toolset.
- CMake (installed or available via Visual Studio).
- Git.

Clone the repository:
```
git clone https://github.com/ryanholloway/sfml-cmake-template.git
cd sfml-cmake-template
```

Configure and build (PowerShell example):
```powershell
# out-of-source build
cmake -S . -B build -A x64 -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Run the executable:

```powershell
# path depends on generator & config
.\build\Release\SfmlTemplate.exe
```

### Notes:
-assets/ is copied into the build output by the CMake POST_BUILD step so the executable can find assets at runtime.