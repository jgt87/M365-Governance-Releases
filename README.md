# M365 Governance releases

This repository holds the releases of M365 Governance and the files that install them. It holds no
source code. The release script of the source repository updates it; do not edit it by hand.

M365 Governance is a local, read-only reporting tool for one Microsoft 365 tenant: which SharePoint
sites exist, who can reach them, how content is shared and how files are labelled.

## Install
On the target machine, with Node.js 24 or newer installed, run in a PowerShell window:
```
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/jgt87/M365-Governance-Releases/main/install.ps1 | iex"
```
The tool installs into `%LOCALAPPDATA%\Programs\M365 Governance`, with no admin rights, and updates
itself from the newest release here each time it starts. Each download is checked against the
release's `SHA256SUMS`.

## What is here
- `install.ps1`: the one-line installer start file.
- `tools/install-main.ps1`, `tools/Release.psm1`, `tools/NodeRuntime.psm1`: the installer and its
  modules.
- Releases: each version's zip and `SHA256SUMS`, with its notes.
