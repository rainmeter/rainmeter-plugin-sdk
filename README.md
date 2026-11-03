# Rainmeter Plugin SDK

The Rainmeter plugin software development kit contains the API, build tools, and examples for creating plugins in C++ and C#.

## Requirements

Install the free [Visual Studio Community](https://visualstudio.microsoft.com/downloads/) edition, version 2022 or later, including Visual Studio 2026. To build both languages, select both workloads below:

| Language | Visual Studio workload and components | Solution | Release platforms |
| --- | --- | --- | --- |
| C++ | **Desktop development with C++**, including the MSVC x86/x64 build tools and one Windows SDK | `C++\SDK-CPP.sln` | `Win32`, `x64` |
| C# | **.NET desktop development**, including the **.NET Framework 4.8 SDK** and **4.8 targeting pack** | `C#\SDK-CS.sln` | `x86`, `x64` |

Keep the required workload components, and omit optional tools you do not need. These samples do not require game, web, mobile, Linux, Azure, MFC, ATL, or C++/CLI workloads/components. Additional components may be needed by your own plugin's dependencies later.

The C++ projects use the installed Visual Studio's default platform toolset. To select a particular installed toolset, set the project's Platform Toolset property or pass an override such as `/p:PlatformToolset=v143` to MSBuild.

The C# projects target **.NET Framework 4.8**, not modern .NET / .NET Core. If the build components are missing, install the [.NET Framework 4.8 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48). The runtime alone does not supply the reference assemblies needed to compile. Computers running these C# plugins also need .NET Framework 4.8 or a compatible later .NET Framework runtime.

Plugins built using this SDK require **Rainmeter 4.5 or later**. The DLL architecture must match the running Rainmeter process: a 32-bit DLL for 32-bit Rainmeter, or a 64-bit DLL for 64-bit Rainmeter. C# plugins also have the .NET Framework runtime requirement above.

## Download

Download the [current SDK snapshot as a ZIP](https://github.com/rainmeter/rainmeter-plugin-sdk/zipball/master) and extract it, or install [Git for Windows](https://git-scm.com/install/windows) and clone the repository:

```powershell
git clone https://github.com/rainmeter/rainmeter-plugin-sdk.git
```

Keep `API`, `C++`, and `C#` in their original relative locations:

```text
rainmeter-plugin-sdk/
  API/
  C++/
    SDK-CPP.sln
    PluginEmpty/
  C#/
    SDK-CS.sln
    PluginEmpty/
```

## Build the examples

Open the appropriate solution in Visual Studio, choose **Release** and the desired platform, and select **Build > Build Solution**. Build both architectures before distributing your plugin.

Alternatively, run the following commands from the SDK root in a **Developer PowerShell for Visual Studio** window:

```powershell
MSBuild.exe '.\C++\SDK-CPP.sln' /t:Rebuild /p:Configuration=Release /p:Platform=x64
MSBuild.exe '.\C++\SDK-CPP.sln' /t:Rebuild /p:Configuration=Release /p:Platform=Win32
MSBuild.exe '.\C#\SDK-CS.sln' /t:Rebuild /p:Configuration=Release /p:Platform=x64
MSBuild.exe '.\C#\SDK-CS.sln' /t:Rebuild /p:Configuration=Release /p:Platform=x86
```

Use the solution for C# builds: the projects use `$(SolutionDir)` to locate the API and the DLL export tool. Preserve the SDK's C# post-build export step; an ordinary managed class-library DLL without the required exports is not a usable Rainmeter plugin.

## Start a plugin

Copy `PluginEmpty` to a new sibling directory inside the appropriate language folder. Rename the project and its files, assign a new project GUID, update the assembly/target name and references, and add the new project to that language's SDK solution. Do not overwrite the original template.

For example, a C++ plugin named `MyPlugin` belongs in `C++\PluginMyPlugin`, and a C# plugin belongs in `C#\PluginMyPlugin`. Its resulting DLL may be named `MyPlugin.dll`.

## Set your plugin version and copyright

Both language templates start with plugin file version **1.0.0.0**. Replace the blank template's `YOUR NAME` copyright placeholder with your name and use the appropriate year. Preserve existing notices when reusing other authors' sample code.

### C++: the `.rc` file

In your copied resource file, update both the numeric `FILEVERSION` and the `FileVersion` string. The former uses commas and the latter uses periods:

```rc
 FILEVERSION 1,0,0,0
```

```rc
            VALUE "FileVersion", "1.0.0.0"
            VALUE "LegalCopyright", "Copyright (C) 2026 Your Name"
```

Keep those version values synchronized. Leave the SDK's `PRODUCTVERSION`, `ProductName`, and architecture-specific `ProductVersion` compatibility entries unchanged, as directed by the template. These are separate from your plugin's file version.

### C#: `AssemblyInfo.cs`

Set the corresponding attributes in your copied project:

```csharp
[assembly: AssemblyCopyright("Copyright (C) 2026 Your Name")]
[assembly: AssemblyVersion("1.0.0.0")]
[assembly: AssemblyFileVersion("1.0.0.0")]
```

The supplied examples explicitly set the file version, matching the C++ resource convention. For a new plugin based on these templates, keep `AssemblyVersion` and `AssemblyFileVersion` synchronized. Leave `AssemblyProduct` and the architecture-specific `AssemblyInformationalVersion` compatibility entries unchanged.

### Before every release

Increase your plugin's numeric file version, rebuild both architectures, and check **Properties > Details** on the resulting DLLs. Rainmeter's Skin Installer uses the file version to decide whether an installed plugin can be replaced; changing only a GitHub release tag or filename does not update that embedded version.

## Documentation

- [Rainmeter developer documentation](https://docs.rainmeter.net/developers/)
- [Plugin anatomy](https://docs.rainmeter.net/developers/plugin/plugin-anatomy/)
- [C++ plugin overview](https://docs.rainmeter.net/developers/plugin/cpp/)
- [C++ API reference](https://docs.rainmeter.net/developers/plugin/cpp/api/)
- [C# plugin overview](https://docs.rainmeter.net/developers/plugin/csharp/)
- [C# API reference](https://docs.rainmeter.net/developers/plugin/csharp/api/)
- [Plugin guidelines](https://docs.rainmeter.net/developers/plugin/guidelines/)
- [Rainmeter source code](https://github.com/rainmeter/rainmeter)
