---
title: NuGet 7.9 Release Notes
description: Release notes for NuGet 7.9 including new features, bug fixes, and DCRs.
author: donnie-msft
ms.date: 12/08/2026
ms.topic: release-notes
ai-usage: ai-generated
---

# NuGet 7.9 Release Notes

NuGet distribution vehicles:

| NuGet version | Available in Visual Studio version | Available in .NET SDK(s) |
|:---|:---|:---|
| [**7.9.0**](https://nuget.org/downloads) | [Visual Studio 2026 version 18.9.0](https://visualstudio.microsoft.com/downloads/) | [10.0.400](https://dotnet.microsoft.com/download/dotnet/10.0)<sup>1</sup> |
| [**7.9.1**](https://nuget.org/downloads) | N/A | [10.0.405](https://dotnet.microsoft.com/download/dotnet/10.0) |

<sup>1</sup> Installed with Visual Studio 2026 with any .NET workload

## Summary: What's new in 7.9.1

* Culture-sensitive comparison of package source mapping patterns can bypass configured package source mappings, which can allow a package to be restored from an unintended source - [#15172](https://github.com/NuGet/Home/issues/15172)
* NuGet could send an authenticated package source's credentials to a different HTTPS origin - [#15171](https://github.com/NuGet/Home/issues/15171)

	> [!NOTE]
	> This is a breaking change if your package source requires requests to a different origin to be authenticated using the source's credentials.

### Security advisory notices

| Advisory | CVE | Description |
|:---|:---|:---|
| [GHSA-7p37-p796-qhh2](https://github.com/NuGet/NuGet.Client/security/advisories/GHSA-7p37-p796-qhh2) | [CVE-2026-136567](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136567) | NuGet Client Remote Code Execution Vulnerability |
| [GHSA-hq73-g22q-j6rf](https://github.com/NuGet/NuGet.Client/security/advisories/GHSA-hq73-g22q-j6rf) | N/A | NuGet Client Information Disclosure Vulnerability |

## Summary: What's New in 7.9.0

### Breaking changes

* SearchFilter changing `PackageTypes` to `PackageType` - [#14941](https://github.com/NuGet/Home/issues/14941)

* Add nullable annotations to NuGet.Protocol - [#14851](https://github.com/NuGet/Home/issues/14851)

* Add deprecation warning for monoandroid TFMs - [#14828](https://github.com/NuGet/Home/issues/14828)

* Report real transitive reference versions in `dotnet nuget why`, not final resolved versions - [#13752](https://github.com/NuGet/Home/issues/13752)

### Issues fixed in this release

#### Restore

* Inconsistent restore results based on restore order - [#13326](https://github.com/NuGet/Home/issues/13326)

* `dotnet restore/build` should work correctly when its MSBuild tasks run repeatedly and in the same process - [#14958](https://github.com/NuGet/Home/issues/14958)

* Restore will start checking audit sources are secure HTTPS - [#14962](https://github.com/NuGet/Home/issues/14962)

* nuget.exe restore `-MSBuildPath` crashes when pointing it to .NET SDK directory - [#14844](https://github.com/NuGet/Home/issues/14844)

* RestoreLockedMode=true & RestoreForceEvaluate=true should error - [#8222](https://github.com/NuGet/Home/issues/8222)

#### CLI

* Revisit deterministic pack - [#8601](https://github.com/NuGet/Home/issues/8601)

* Use a deterministic order for files when calculating psmdcp hash - [#14916](https://github.com/NuGet/Home/issues/14916)

* Capability discovery for SearchFilter.PackageTypes across PackageSearchResource implementations - [#14936](https://github.com/NuGet/Home/issues/14936)

* Don't require the usage of `RootCommand` to wire up the NuGet System.CommandLine commands - [#14939](https://github.com/NuGet/Home/issues/14939)

* static graph restore doesn't handle relative paths for RestoreSource correctly - [#14904](https://github.com/NuGet/Home/issues/14904)

* Show certificate CRL and OCSP URLs in `dotnet nuget verify` output - [#14780](https://github.com/NuGet/Home/issues/14780)

* dotnet nuget why on non-sdk style project's assets file doesn't work - [#14695](https://github.com/NuGet/Home/issues/14695)

* dotnet add package incorrectly adds PrivateAssets to the PackageVersion item - [#14601](https://github.com/NuGet/Home/issues/14601)


#### Package Manager UI in Visual Studio

* Installed packages load all version info before returning, taking a long time to load on slow feeds - [#14964](https://github.com/NuGet/Home/issues/14964)

* [Bug Bash] The vulnerable warning icon shows incorrectly on the right panel of "Installed" tab in solution-level PM UI - [#14322](https://github.com/NuGet/Home/issues/14322)

* [Bug Bash] The warning icon on the right of installed vulnerable package version doesn’t show for the lower version in "Installed" tab and “Consolidate” tab of solution-level PM UI - [#14024](https://github.com/NuGet/Home/issues/14024)

* [Bug Bash] The status of the new installed package which doesn’t match the package pattern was shown incorrectly in ‘Browse’ tab - [#14923](https://github.com/NuGet/Home/issues/14923)

* The error “the JSON value could not be converted to System.Int64” occurs when selecting a valid devops source in the ‘Package Source’ dropdown list on PM UI - [#14943](https://github.com/NuGet/Home/issues/14943)

* [Bug Bash][Unstable] An error “A project with ID ‘XXXXXXX-XXXXXXX’ was not found” occurred after installing a package with PackageReference format into a Console App (.NET Framework 4.8.1) - [#12397](https://github.com/NuGet/Home/issues/12397)

#### NuGet SDK

* [Epic]Migrate NuGet client libraries from Newtonsoft.Json to System.Text.Json deserialization - [#14846](https://github.com/NuGet/Home/issues/14846)

* Annotate Newtonsoft.Json deserialization code path - [#14934](https://github.com/NuGet/Home/issues/14934)

#### NuGet MCP Server

* The NuGet Solver tool is still unavailable after the NuGet MCP Server is enabled from MCP Server Manager - [#14912](https://github.com/NuGet/Home/issues/14912)

#### Engineering

* Remove unused Package Reference upgrade InfoBar in PM UI - [#14968](https://github.com/NuGet/Home/issues/14968)

* RuntimeEnvironmentHelper: remove Lazy for basic platform checks - [#14951](https://github.com/NuGet/Home/issues/14951)

* Remove `feature switch || runtime check()` used in nuget.client repo - [#14944](https://github.com/NuGet/Home/issues/14944)

* Failed to update binding redirects error needs more information - [#14940](https://github.com/NuGet/Home/issues/14940)

* Remove `PackageSearchResourceV3(NuGet.Protocol.RawSearchResourceV3 searchResource) ` constructor - [#14935](https://github.com/NuGet/Home/issues/14935)

* Migrate NuGet's dotnet CLI commands to System.CommandLine - [#14848](https://github.com/NuGet/Home/issues/14848)

[List of commits in this release](https://github.com/NuGet/NuGet.Client/compare/7.8.0.59...7.9.0.83)

### Community contributions

Thank you to all the contributors who helped make this NuGet release awesome!

* [OvesN](https://github.com/NuGet/NuGet.Client/pull/7537)
  * [7537](https://github.com/NuGet/NuGet.Client/pull/7537) Mark GetRestoreProjectStyleTask as MSBuild-multithreadable
  * [7534](https://github.com/NuGet/NuGet.Client/pull/7534) Mark WarnForInvalidProjectsTask as MSBuild-multithreadable
  * [7536](https://github.com/NuGet/NuGet.Client/pull/7536) Migrate GetRestoreProjectReferencesTask to the multithreadable model
* [JanProvaznik](https://github.com/NuGet/NuGet.Client/pull/7509)
  * [7509](https://github.com/NuGet/NuGet.Client/pull/7509) Annotate trivial Nuget.Build.Tasks for multithreadable MSBuild execution  
  * [7508](https://github.com/NuGet/NuGet.Client/pull/7508) Bump MSBuild to 18.6.3 for NET compilation of Nuget.Build.Tasks.dll
* [sbomer](https://github.com/NuGet/NuGet.Client/pull/7511)
  * [7511](https://github.com/NuGet/NuGet.Client/pull/7511) Skip NU1703 for empty MonoAndroid assets
* [omajid](https://github.com/NuGet/NuGet.Client/pull/7410)
  * [7410](https://github.com/NuGet/NuGet.Client/pull/7410) Make PackageBuilder.CalcPsmdcpName deterministic
* [liliankasem](https://github.com/NuGet/NuGet.Client/pull/7395)
  * [7395](https://github.com/NuGet/NuGet.Client/pull/7395) Fix package type query parameter for V3 search, add capability check
* [nareshjo](https://github.com/NuGet/NuGet.Client/pull/7405)
  * [7405](https://github.com/NuGet/NuGet.Client/pull/7405) Fix VS allocation issue: NuGet restore content-file glob matching
* [333fred](https://github.com/NuGet/NuGet.Client/pull/7407)
  * [7407](https://github.com/NuGet/NuGet.Client/pull/7407) Fix nullable annotation on LoadSpecificSettings