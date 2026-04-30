# ET Framework 9.0 (西施) - Agent Instructions

## Overview

ET is a C# game client+server dual-end framework built on Unity3D (client) and .NET 8 (server). The codebase is a Unity project with modular ET Packages. See `README.md` and `Book/1.1运行指南.md` for full documentation.

## Cursor Cloud specific instructions

### Architecture

- **Unity client** requires Unity Editor 6000.0.25f1 (not available in Cloud VM)
- **DotNet server** builds and runs headlessly via `dotnet` CLI
- ET Packages (`cn.etetet.*`) are modular Unity packages hosted on GitHub Package Registry. In Cloud VM they are cloned from `ET-Packages` GitHub org repos into `Packages/`

### Building the Server

A server-only solution file `ET.Server.sln` is used for headless builds (the full `ET.sln` references Unity-generated `.csproj` files that don't exist without Unity):

```
dotnet build ET.Server.sln -c Debug
```

Output goes to `Bin/` directory.

### Code Generation (must run before build if proto/excel files change)

- **Proto2CS**: `cd /workspace && dotnet Packages/cn.etetet.proto/DotNet~/Exe/ET.Proto2CS.dll`
- **ExcelExporter**: `cd /workspace && dotnet Packages/cn.etetet.excel/DotNet~/Exe/ET.ExcelExporter.dll`

Both tools have pre-built executables in their `DotNet~/Exe/` directories and must be run from the workspace root.

### Running the Server

From the workspace root (NOT from `Bin/`):

```
dotnet Bin/ET.App.dll --Console=1 --SceneName=StateSync --Process=1
```

The server creates Router (102-105), Realm, Gate, Location, and Map scenes. Logs are written to `Logs/` directory.

### Key Gotchas

1. **Unity.Mathematics dependency**: The `ET.Mathematics` project requires `Library/PackageCache/com.unity.mathematics@1.3.2/` which is normally provided by Unity. In Cloud VM, this is downloaded from the Unity npm registry and extracted manually.

2. **Path separators**: `.csproj` files use Windows-style backslash paths (`Packages\cn.etetet.*\Scripts\...`). MSBuild on Linux handles this, but be aware when debugging path issues.

3. **`$(SolutionDir)` must be set**: Build individual `.csproj` files via the solution (not standalone), otherwise `$(SolutionDir)` is empty and glob patterns won't resolve.

4. **NLog.config**: Must be present in `Bin/` directory. Source: `Packages/cn.etetet.loader/Scripts/Loader/Server/NLog.config`.

5. **ET Packages are gitignored**: `Packages/.gitignore` excludes `cn.etetet.*`. They must be cloned from GitHub on each fresh environment setup.

6. **`#if DOTNET` guards**: Server-only code uses `#if DOTNET` preprocessor directive. DotNet csproj files define this symbol.

### Lint / Static Analysis

The project uses Roslyn Analyzers and Source Generators (`cn.etetet.sourcegenerator`) for compile-time checks. `TreatWarningsAsErrors` is enabled in `Directory.Build.props`. The build itself acts as the lint step - a successful `dotnet build` means code passes all analysis rules.

### Testing

ET provides a robot testing framework for integration/unit tests. Tests are written as robot cases (see `cn.etetet.statesync/Scripts/Model/Server/Robot/Case/`). Running them requires the full server environment.
