---
title: NuGet 8.1 Release Notes
description: Release notes for NuGet 8.1 including new features, bug fixes, and DCRs.
author: jeffkl
ms.date: 12/08/2026
ms.topic: release-notes
ai-usage: ai-generated
---

# NuGet 8.1 Release Notes

NuGet distribution vehicles:

| NuGet version | Available in Visual Studio version | Available in .NET SDK(s) |
|:---|:---|:---|
| [**8.1.0**](https://nuget.org/downloads) | [Visual Studio 2026 version 18.13.0](https://visualstudio.microsoft.com/downloads/) | N/A |

> [!NOTE]
> Visual Studio-only release.
> NuGet SDK packages are published quarterly with .NET.

## Summary: What's new in 8.1.0

### Issues fixed in this release

* Visual Studio now tries credential providers before it prompts you for credentials - [#10994](https://github.com/NuGet/Home/issues/10994)

* NU1900 warnings now show the underlying cause of the failure - [#15102](https://github.com/NuGet/Home/issues/15102)

* NuGet could send an authenticated package source's credentials to a different HTTPS origin - [#15171](https://github.com/NuGet/Home/issues/15171)

	> [!NOTE]
	> This is a breaking change if your package source requires requests to a different origin to be authenticated using the source's credentials.

### Security advisory notices

| Advisory | CVE | Description |
|:---|:---|:---|
| [GHSA-hq73-g22q-j6rf](https://github.com/NuGet/NuGet.Client/security/advisories/GHSA-hq73-g22q-j6rf) | N/A | NuGet Client Information Disclosure Vulnerability |

[List of commits in this release](https://github.com/NuGet/NuGet.Client/compare/8.0.0.37...8.1.0.42)

### Community contributions

Thank you to all the contributors who helped make this NuGet release awesome!

* [baronfel](https://github.com/baronfel) migrated the global.json SDK reader ([NuGet/NuGet.Client#7755](https://github.com/NuGet/NuGet.Client/pull/7755)) and runtime graph reading ([NuGet/NuGet.Client#7717](https://github.com/NuGet/NuGet.Client/pull/7717)) to System.Text.Json.
