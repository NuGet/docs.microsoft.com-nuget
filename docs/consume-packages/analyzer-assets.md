---
title: Analyzer assets in project.assets.json
description: Use RestoreEnableAnalyzerAssets so NuGet restore records analyzer assets and applies IncludeAssets, ExcludeAssets, and PrivateAssets to analyzers.
author: martinrrm
ms.author: mruizmares
ms.date: 12/15/2026
ms.update-cycle: 1095-days
ms.topic: concept-article
ai-usage: ai-generated
---

# Analyzer assets in project.assets.json

Packages can deliver [.NET Compiler Platform (Roslyn) analyzers and source generators](../guides/analyzers-conventions.md) in their `analyzers` folder.
Historically, NuGet restore didn't record these files in `project.assets.json`.
Instead, the .NET SDK scanned each package's files to find analyzers at build time.
That scan doesn't know about asset filtering, so analyzers were passed to the compiler even when `ExcludeAssets` or `PrivateAssets` should have removed them.

When you opt in with the `RestoreEnableAnalyzerAssets` property, restore writes an `analyzers` group for each package in `project.assets.json`.
This group respects [`IncludeAssets`, `ExcludeAssets`, and `PrivateAssets`](package-references-in-project-files.md#controlling-dependency-assets) the same way the `compile`, `runtime`, and `native` groups do.
The .NET SDK then decides which analyzers to apply from the assets file instead of scanning the package folder.

## Requirements

Restore and build each handle half of this feature, and each half ships in a different release:

| Part | What it does | Available starting with |
|---|---|---|
| Restore | Writes the filtered `analyzers` group to `project.assets.json`. | NuGet 8.0, which ships with Visual Studio 2026 version 18.12 and .NET SDK 11.0.100. |
| Build | Passes the analyzers from the `analyzers` group to the compiler. | .NET 12 SDK, starting with .NET 12 Preview 1. |

The feature also has the following requirements:

- The project must use [PackageReference](package-references-in-project-files.md).
  `packages.config` projects aren't affected.
- The build half is part of the .NET SDK, so it applies only to SDK-style projects.

The feature doesn't depend on the target framework.
Restore honors `RestoreEnableAnalyzerAssets` for every target framework, including .NET Framework and .NET Standard.

> [!IMPORTANT]
> When you build with a .NET 11 SDK, restore records the filtered analyzer assets, but the build still loads analyzers from each package's `analyzers` folder.
> Enabling the property changes `project.assets.json`, but it doesn't change which analyzers your build uses until you build with the .NET 12 SDK.
> In the meantime, you can use the assets file to preview which analyzers your build will use, and to fix reference issues before they affect your build.

## Enable analyzer assets

Set `RestoreEnableAnalyzerAssets` to `true` in your project file, or in a `Directory.Build.props` file to enable it for every project in your repository:

```xml
<PropertyGroup>
  <RestoreEnableAnalyzerAssets>true</RestoreEnableAnalyzerAssets>
</PropertyGroup>
```

The default value is `false`.
The setting applies to the whole project.
In a multi-targeted project, enabling it for any one target framework enables it for all of the project's target frameworks.

Restore again after you change the property.
The setting is part of restore's inputs, so changing it invalidates a no-op restore and regenerates `project.assets.json`.

## How restore records analyzers

With the feature enabled, restore adds an `analyzers` group to each package entry under `targets` in `project.assets.json`.
Restore also records that the feature is enabled by writing `"restoreEnableAnalyzerAssets": true` in the `project.restore` section of the file.

### Which files are recorded

Restore treats every `.dll` file anywhere under the package's `analyzers` folder as an analyzer assembly, except satellite `.resources.dll` assemblies.
It doesn't assume a fixed folder layout.

Restore lists every analyzer assembly in the package, regardless of its language or compiler version.
For example, a C# project still gets an entry for `analyzers/dotnet/vb/MyAnalyzer.dll`.
The build uses the metadata on each entry to decide which analyzers apply.

### Selection metadata

Restore inspects the folder names in each analyzer's path and adds the following metadata to its entry:

| Metadata | Derived from | Value when the segment is missing |
|---|---|---|
| `codeLanguage` | A `cs`, `vb`, or `fs` folder anywhere in the path. | `any` |
| `compilerApiVersion` | A `roslynX.Y` folder anywhere in the path, such as `roslyn4.8`. | Omitted. |

The language and compiler version folders can appear at any depth and in either order.
For the recommended package layout, see [Analyzer NuGet formats](../guides/analyzers-conventions.md).

### Example

The following example shows the `analyzers` group for a package that contains C# analyzers for two Roslyn versions and a language-independent analyzer:

```json
"targets": {
  "net8.0": {
    "Contoso.Analyzers/1.0.0": {
      "type": "package",
      "compile": {
        "lib/net8.0/Contoso.Analyzers.Annotations.dll": {}
      },
      "runtime": {
        "lib/net8.0/Contoso.Analyzers.Annotations.dll": {}
      },
      "analyzers": {
        "analyzers/dotnet/Contoso.Analyzers.Common.dll": {
          "codeLanguage": "any"
        },
        "analyzers/dotnet/roslyn4.0/cs/Contoso.Analyzers.dll": {
          "codeLanguage": "cs",
          "compilerApiVersion": "roslyn4.0"
        },
        "analyzers/dotnet/roslyn4.8/cs/Contoso.Analyzers.dll": {
          "codeLanguage": "cs",
          "compilerApiVersion": "roslyn4.8"
        }
      }
    }
  }
}
```

### Excluded analyzers

When asset filtering removes a package's analyzers, restore replaces the group's entries with a single `_._` placeholder, the same way it does for other excluded asset groups.
The placeholder has no metadata:

```json
"Contoso.Analyzers/1.0.0": {
  "type": "package",
  "analyzers": {
    "analyzers/dotnet/_._": {}
  }
}
```

A placeholder means the package contains analyzers, but this project doesn't use them.

## How the build selects analyzers

Starting with the .NET 12 SDK, the build reads the `analyzers` group and selects analyzers as follows:

- An entry applies when its `codeLanguage` matches the project's language or is `any`.
- An entry without `compilerApiVersion` applies to every compiler version.
- For entries with `compilerApiVersion`, the build skips versions that are greater than the compiler in use, and then uses only the entries with the highest remaining version.
  It makes this choice separately for each package.
- If the compiler version isn't known, for example in F# projects, every entry is treated as version-independent.
- Placeholder entries are never passed to the compiler.

The build doesn't read the `RestoreEnableAnalyzerAssets` property itself.
It uses the `analyzers` group only when `project.assets.json` records that restore enabled the feature.
If the feature is enabled and a package has no `analyzers` group, the build doesn't fall back to scanning the package folder.

When the feature is disabled, or when you build with a .NET SDK earlier than .NET 12, the build keeps the previous behavior and scans each package's `analyzers` folder.

To see which analyzers the build passes to the compiler, build with a binary log, for example `dotnet build -bl`, and inspect the `Analyzer` items.

## How asset filtering affects analyzers

With the feature enabled, the `analyzers` asset value works like every other asset value.

| Metadata | Effect on analyzers |
|---|---|
| `ExcludeAssets="analyzers"` | The project doesn't use the package's analyzers. |
| `IncludeAssets` without `analyzers` | The project doesn't use the package's analyzers. For example, `IncludeAssets="compile;runtime"` excludes them. |
| `PrivateAssets` with `analyzers` | The project uses the analyzers, but they don't flow to projects or packages that depend on this project. |

### Transitive analyzers

The default value of `PrivateAssets` is `contentfiles;analyzers;build`.
This means analyzers from a package don't flow past the project that references it, unless that reference sets `PrivateAssets` to a value that doesn't include `analyzers`.

Consider the following dependency chain:

```
App -> Library -> Contoso.Analyzers
```

If `Library` references `Contoso.Analyzers` with the default `PrivateAssets`, `Library` uses the analyzers but `App` doesn't.
In `App`'s assets file, `Contoso.Analyzers` has a `_._` placeholder in its `analyzers` group.

Without the feature, or when you build with a .NET 11 SDK, `App` gets the analyzers anyway, because the build doesn't apply asset filtering to analyzers.
That's the main behavior change you might notice when the build starts using the `analyzers` group.

To let analyzers flow to consuming projects, set `PrivateAssets` explicitly on the reference:

```xml
<PackageReference Include="Contoso.Analyzers" Version="1.0.0" PrivateAssets="none" />
```

## Guidance for package authors

When you pack a project, `PrivateAssets` on a `PackageReference` becomes an `exclude` attribute on the dependency in your `.nuspec`.
With the default `PrivateAssets`, the dependency is written with `exclude="Build,Analyzers"`.
When consumers enable this feature and build with the .NET 12 SDK, they no longer get analyzers or source generators from that dependency.

If your package depends on another package whose analyzers or source generators your consumers need, for example a source generator that produces code your public API requires, set `PrivateAssets` so that `analyzers` isn't excluded:

```xml
<PackageReference Include="Contoso.Generators" Version="2.1.0" PrivateAssets="none" />
```

The packed dependency then uses `include="All"`, and the analyzers flow to your consumers whether or not they enable the feature.

> [!TIP]
> To check your package, create a test project, enable `RestoreEnableAnalyzerAssets`, reference only your package, and restore with NuGet 8.0 or later.
> If the dependency's entry in `project.assets.json` shows a `_._` placeholder in its `analyzers` group, consumers who enable the feature won't get those analyzers.

## Troubleshoot changes after you enable the feature

When the build uses the `analyzers` group, asset filtering applies to analyzers, so enabling the feature can change your build:

- You might see fewer analyzer warnings or errors, because analyzers that should have been excluded are no longer applied.
- Builds that use `TreatWarningsAsErrors` might pass where they failed before, or fail where they passed before.
- Code that a source generator produced might be missing, which causes compiler errors such as missing types or members.
  This usually happens when a generator was reaching your project transitively through a dependency that sets the default `PrivateAssets`.

To find the cause, open `obj/project.assets.json` and check the package's `analyzers` group for each target framework.
A `_._` placeholder means asset filtering excluded the analyzers.
To restore them, add a direct `PackageReference` to the package that contains the analyzers, or ask the author of the package that depends on it to change its `PrivateAssets`.

To turn the feature off, set the property to `false`:

```xml
<PropertyGroup>
  <RestoreEnableAnalyzerAssets>false</RestoreEnableAnalyzerAssets>
</PropertyGroup>
```

## Related content

- [Controlling dependency assets](package-references-in-project-files.md#controlling-dependency-assets)
- [Analyzer NuGet formats](../guides/analyzers-conventions.md)
- [pack and restore as MSBuild targets](../reference/msbuild-targets.md#restore-properties)
- [NuGet 8.0 release notes](../release-notes/NuGet-8.0.md)
- [Design specification: project.assets.json should indicate analyzer assets](https://github.com/NuGet/Home/blob/dev/accepted/2025/indicate-analyzer-assets.md)

  continued
- b

```json
{
  "a": {
    "b": 1
  }
}
```

| a | b |
|---|---|
end (x) [y] 'z' `w`
