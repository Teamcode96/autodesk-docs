<h1 align="center">Autodesk Docs - Cloud Document Management on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Autodesk Docs - drawing sets, version control, review workflows, construction document management</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Autodesk Docs on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Install Guide</h2>

<p align="center">
  <a href="https://teamcode96.github.io/autodesk-docs/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added sheet-level comparison inside the Drawings viewer so revisions between two published sets are highlighted side by side.
* Fixed a bug where PDF markups placed offline were dropped from the sync queue after reconnecting to the project.
* Improved initial load time for projects with more than 5,000 sheets by caching the sheet index locally.
* Removed the legacy Transmittals panel from the desktop ribbon; transmittals now open only in the web viewer.
* Updated the bundled Autodesk Desktop Connector dependency to 16.11.0 for faster file locking on network drives.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-10 | Sheet comparison viewer, offline markup sync fix, faster sheet index |
| 2026.2 | 2026-01-14 | Review workflow approvals, markup export to PDF, connector 16.10 |
| 2026.1 | 2025-12-03 | Issue pin grouping, custom approval stamps, project search filters |
| 2025.12 | 2025-11-05 | Version history restore, sheet set permissions, viewer zoom fix |
| 2025.11 | 2025-10-08 | Drawing set publishing queue, markup layers, sign-in token refresh |

## Core features

* Manage drawing sets as published packages with sheet numbers, revisions and issue dates.
* Track version history for every uploaded file and restore any prior version from the Details panel.
* Review drawings with markups, comments and approval stamps that sync between desktop and web.
* Create and assign issues pinned to sheet coordinates, with status tracking through the Issues tab.
* Control access per project, folder and sheet set with role-based permissions.
* Publish Revit and AutoCAD files to the project using the Autodesk Desktop Connector.
* Search sheets and files by number, title, discipline and custom attributes.
* Work offline on cached sheets and reconcile changes when the connection returns.

## Migration from previous versions
​
Version 2026.3 changes how transmittals are handled: the desktop Transmittals panel is gone and transmittals are created and sent from the web viewer only. Projects upgraded from 2025.x keep their existing transmittal records, but the desktop export to PDF is no longer available. Sheet comparison now requires both sets to be published, so unpublished local sheets will not appear in the comparison picker.

Before upgrading, run the Desktop Connector backup from Settings > Project Cache > Export, and close any open Revit or AutoCAD sessions holding locked files. Install 2026.3 through Autodesk Access, then reopen each project once to let the local sheet index rebuild. If you rely on transmittals, export any pending desktop transmittals to PDF before installing.

## FAQ

### Why did my transmittals disappear from the desktop ribbon?

The Transmittals panel was removed in 2026.3. Existing transmittals are unchanged and open from the Transmittals tab in the web viewer, where new transmittals are now created.

### Can I compare two unpublished sheet sets?
​
No. Sheet comparison in the Drawings viewer only lists published sets, because revision data is generated at publish time. Publish the set first, then reopen the comparison picker.

### What happens to offline markups if my laptop sleeps mid-review?
​
Markups are written to the local project cache and queued for upload. In 2026.3 the queue survives sleep, sign-out and lost connections, and uploads on the next successful sync.

### Does restoring a file version affect issues pinned to that file?

Issues stay attached to the file, not the version. Their pins remain on the latest version, and the issue history records which version was current when the pin was placed.

## Notes

Autodesk Docs and Autodesk Desktop Connector are trademarks or registered trademarks of Autodesk, Inc. Windows is a trademark of Microsoft Corporation. Version numbers and release dates shown here reflect published updates and may differ by region or subscription plan.

<!-- m:74d7c9b69a -->

