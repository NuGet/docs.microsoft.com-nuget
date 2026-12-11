---
title: NuGet 8.2 Release Notes
description: Release notes for NuGet 8.2 including new features, bug fixes, and DCRs.
author: kartheekp-ms
ms.date: 12/10/2026
ms.topic: release-notes
ai-usage: ai-generated
---

# NuGet 8.2 Release Notes

NuGet distribution vehicles:

| NuGet version | Available in Visual Studio version | Available in .NET SDK(s) |
|:---|:---|:---|
| **8.2.0** | [Visual Studio 2026 version 18.14](https://visualstudio.microsoft.com/downloads/) | N/A |

## Summary: What's new in 8.2.0

### Breaking changes

* NuGet no longer sends an authenticated package source's credentials to a different HTTPS origin - [#15171](https://github.com/NuGet/Home/issues/15171)

	> [!NOTE]
	> This breaks package sources that require the source's credentials for requests to a different origin.

### Issues fixed in this release

* MSBuild static graph restore now runs natively on ARM64 on Windows 11, version 24H2 or later, with .NET Framework 4.8.1 - [#15113](https://github.com/NuGet/Home/issues/15113)

* NuGet rejects package IDs that end with a newline - [#15139](https://github.com/NuGet/Home/issues/15139)

* Visual Studio again saves package-source credentials after you sign in and select **Remember**, replacing credentials from versions 18.11 and earlier - [#15156](https://github.com/NuGet/Home/issues/15156)

* Fixed an intermittent issue where static graph restore could skip projects - [#15119](https://github.com/NuGet/Home/issues/15119)

* NuGet now reports NU1701 for each affected target framework when a package is restored using `AssetTargetFallback` - [#14815](https://github.com/NuGet/Home/issues/14815)

* Fixed a typo in the error message that requires HTTPS for the repository signatures resource - [#14419](https://github.com/NuGet/Home/issues/14419)

* Package search now identifies the V2 source that returned an invalid response instead of showing a raw XML error - [#14294](https://github.com/NuGet/Home/issues/14294)

* Errors reading `NuGet.Config` now include the underlying error message - [#12651](https://github.com/NuGet/Home/issues/12651)

* Package search no longer waits before sending its first request to a V2 feed - [#12195](https://github.com/NuGet/Home/issues/12195)

[List of commits in this release](https://github.com/NuGet/NuGet.Client/compare/8.1.0.42...8.2.0.28)

### Community contributions

Thank you to the community contributors who helped with this release.

* [AsadIqbal-Dev](https://github.com/AsadIqbal-Dev)
  * [NuGet/NuGet.Client#7845](https://github.com/NuGet/NuGet.Client/pull/7845) Report NU1701 for each affected target framework
  * [NuGet/NuGet.Client#7841](https://github.com/NuGet/NuGet.Client/pull/7841) Remove the delay on the first V2 feed search request
  * [NuGet/NuGet.Client#7842](https://github.com/NuGet/NuGet.Client/pull/7842) Correct the HTTPS error message for the repository signatures resource
  * [NuGet/NuGet.Client#7843](https://github.com/NuGet/NuGet.Client/pull/7843) Include the underlying error when NuGet cannot read `NuGet.Config`
  * [NuGet/NuGet.Client#7815](https://github.com/NuGet/NuGet.Client/pull/7815) Report which V2 source returned an invalid search response

* [zivkan](https://github.com/zivkan)
  * [NuGet/NuGet.Client#7893](https://github.com/NuGet/NuGet.Client/pull/7893) Restore credential persistence in the Visual Studio package source prompt
