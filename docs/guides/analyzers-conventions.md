---
title: .NET Compiler Platform Analyzer Formats for NuGet
description: Conventions for .NET analyzers that are packaged and distributed with NuGet packages that implement an API or library.
author: JonDouglas
ms.author: jodou
ms.date: 12/15/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Analyzer NuGet formats

The .NET Compiler Platform (also known as "Roslyn") allows developers to create [analyzers](https://github.com/dotnet/roslyn/blob/main/docs/wiki/How-To-Write-a-C%23-Analyzer-and-Code-Fix.md) that examine the syntax tree and semantics of code as it's being written. This provides developers with a way to create domain-specific analysis tools, such as those that would help guide the use of a particular API or library. You can find more information on the [.NET/Roslyn](https://github.com/dotnet/roslyn/wiki) GitHub wiki. Also see the article, [Use Roslyn to Write a Live Code Analyzer for your API](/archive/msdn-magazine/2014/special-issue/csharp-and-visual-basic-use-roslyn-to-write-a-live-code-analyzer-for-your-api) in MSDN Magazine.

Analyzers themselves are typically packaged and distributed as part of the NuGet packages that implement the API or library in question.

For a good example, see the [CommunityToolkit.Mvvm 8.4.2](https://www.nuget.org/packages/CommunityToolkit.Mvvm/8.4.2) package, which includes the following analyzer assemblies:

- analyzers\dotnet\roslyn4.0\cs\CommunityToolkit.Mvvm.SourceGenerators.dll
- analyzers\dotnet\roslyn4.3\cs\CommunityToolkit.Mvvm.SourceGenerators.dll
- analyzers\dotnet\roslyn4.12\cs\CommunityToolkit.Mvvm.SourceGenerators.dll
- analyzers\dotnet\roslyn5.0\cs\CommunityToolkit.Mvvm.SourceGenerators.dll
- analyzers\dotnet\roslyn4.0\cs\CommunityToolkit.Mvvm.CodeFixers.dll
- analyzers\dotnet\roslyn4.3\cs\CommunityToolkit.Mvvm.CodeFixers.dll
- analyzers\dotnet\roslyn4.12\cs\CommunityToolkit.Mvvm.CodeFixers.dll
- analyzers\dotnet\roslyn5.0\cs\CommunityToolkit.Mvvm.CodeFixers.dll

The analyzer DLLs are placed in the `analyzers` folder, with a separate copy for each Roslyn compiler API version that the package supports.
The package also includes targets files in its `build` and `buildTransitive` folders, which provide supporting build logic to the project and to projects that reference it.


## Analyzers path format

The use of the `analyzers` folder is similar to that used for [target frameworks](../create-packages/supporting-multiple-target-frameworks.md), except the specifiers in the path describe the compiler and language that load the analyzer instead of a target framework.
Analyzer assemblies are `.dll` files anywhere under the `analyzers` folder, except satellite `.resources.dll` assemblies.
The general format is as follows:

```
$/analyzers/dotnet/{compiler_api_version}/{supported_language}/{analyzer_name}.dll
```

- **dotnet**: the conventional folder for analyzers.
  It isn't used to select analyzers.
- **compiler_api_version**: the *optional* minimum Roslyn compiler API version that the analyzer requires, in the form `roslyn{major}.{minor}`, such as `roslyn4.0`.
  When a package contains analyzers for more than one compiler API version, the .NET SDK uses only the analyzers for the highest version that's less than or equal to the version of the compiler that builds the project.
  If no compiler API version is specified, the DLL is assumed to apply to all compiler versions.
- **supported_language**: the *optional* language for which the DLL applies, one of `cs` (C#), `vb` (Visual Basic), and `fs` (F#).
  The language indicates that the analyzer should be loaded only for a project using that language.
  If no language is specified, the DLL is assumed to apply to all languages that support analyzers.
- **analyzer_name**: specifies the DLLs of the analyzer.
  If you need additional files beyond DLLs, they must be included through a targets or properties files.

The compiler API version and language folders can appear at any depth under `analyzers` and in either order, but the order shown is the most common.
For example:

| Path | Applies to |
|---|---|
| `analyzers/dotnet/MyAnalyzer.dll` | Projects in any language that supports analyzers, with any compiler version. |
| `analyzers/dotnet/cs/MyAnalyzer.dll` | C# projects, with any compiler version. |
| `analyzers/dotnet/roslyn4.0/cs/MyAnalyzer.dll` | C# projects that build with Roslyn 4.0 or later, unless the package also contains a folder for a later version that the compiler supports. |

> [!NOTE]
> The .NET SDK supports compiler API version folders starting with .NET 6.
> Earlier SDKs load the analyzers from every compiler API version folder.
> If your package needs to support earlier SDKs, include a targets file that removes the extra analyzers when the `SupportsRoslynComponentVersioning` property isn't `true`.

When a project enables `RestoreEnableAnalyzerAssets`, NuGet restore records these assemblies in `project.assets.json`, with `codeLanguage` and `compilerApiVersion` metadata derived from each path, and applies asset filtering to them.
For more information, see [Analyzer assets in project.assets.json](../consume-packages/analyzer-assets.md).


## Install and uninstall scripts

If the user's project is using `packages.config`, the MSBuild script that picks up the analyzer does not come into play, so you should place `install.ps1` and `uninstall.ps1` in the `tools` folder with the contents that are described below.

> [!NOTE]
> These scripts add only the DLLs directly in each folder under `analyzers`, such as `analyzers\dotnet`, and in its `cs` or `vb` folder.
> They don't select analyzers from compiler API version folders, so `packages.config` projects don't get analyzers that your package places only in those folders.

**install.ps1 file contents**

```ps
param($installPath, $toolsPath, $package, $project)

$analyzersPaths = Join-Path (Join-Path (Split-Path -Path $toolsPath -Parent) "analyzers" ) * -Resolve

foreach($analyzersPath in $analyzersPaths)
{
    # Install the language agnostic analyzers.
    if (Test-Path $analyzersPath)
    {
        foreach ($analyzerFilePath in Get-ChildItem $analyzersPath -Filter *.dll)
        {
            if($project.Object.AnalyzerReferences)
            {
                $project.Object.AnalyzerReferences.Add($analyzerFilePath.FullName)
            }
        }
    }
}

$project.Type # gives the language name like (C# or VB.NET)
$languageFolder = ""
if($project.Type -eq "C#")
{
    $languageFolder = "cs"
}
if($project.Type -eq "VB.NET")
{
    $languageFolder = "vb"
}
if($languageFolder -eq "")
{
    return
}

foreach($analyzersPath in $analyzersPaths)
{
    # Install language specific analyzers.
    $languageAnalyzersPath = join-path $analyzersPath $languageFolder
    if (Test-Path $languageAnalyzersPath)
    {
        foreach ($analyzerFilePath in Get-ChildItem $languageAnalyzersPath -Filter *.dll)
        {
            if($project.Object.AnalyzerReferences)
            {
                $project.Object.AnalyzerReferences.Add($analyzerFilePath.FullName)
            }
        }
    }
}
```


**uninstall.ps1 file contents**

```ps
param($installPath, $toolsPath, $package, $project)

$analyzersPaths = Join-Path (Join-Path (Split-Path -Path $toolsPath -Parent) "analyzers" ) * -Resolve

foreach($analyzersPath in $analyzersPaths)
{
    # Uninstall the language agnostic analyzers.
    if (Test-Path $analyzersPath)
    {
        foreach ($analyzerFilePath in Get-ChildItem $analyzersPath -Filter *.dll)
        {
            if($project.Object.AnalyzerReferences)
            {
                $project.Object.AnalyzerReferences.Remove($analyzerFilePath.FullName)
            }
        }
    }
}

$project.Type # gives the language name like (C# or VB.NET)
$languageFolder = ""
if($project.Type -eq "C#")
{
    $languageFolder = "cs"
}
if($project.Type -eq "VB.NET")
{
    $languageFolder = "vb"
}
if($languageFolder -eq "")
{
    return
}

foreach($analyzersPath in $analyzersPaths)
{
    # Uninstall language specific analyzers.
    $languageAnalyzersPath = join-path $analyzersPath $languageFolder
    if (Test-Path $languageAnalyzersPath)
    {
        foreach ($analyzerFilePath in Get-ChildItem $languageAnalyzersPath -Filter *.dll)
        {
            if($project.Object.AnalyzerReferences)
            {
                try
                {
                    $project.Object.AnalyzerReferences.Remove($analyzerFilePath.FullName)
                }
                catch
                {

                }
            }
        }
    }
}
```
