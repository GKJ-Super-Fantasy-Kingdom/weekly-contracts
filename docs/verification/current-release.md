# Current release

- Status — Local package verified.
- Package — WeeklyContracts 0.1.5
- Game — Super Fantasy Kingdom 0.8.071
- ZIP filename — WeeklyContracts-0.1.5.zip
- ZIP SHA-256 — c6298e66b2d7804a9a676b02d0aa52a39eaa186e2835ed51b63a8bc9875c09ca
- DLL SHA-256 — a0a344669062ecebfb65b03b44b856c3901f62410f02f7571c50b280ddc4b654
- Verified on — 2026-12-01
- Evidence scope — Installed game checks, package verification and managed-code equivalence with the live-tested candidate.

## Build and package inputs

- [Build project](../../WeeklyContracts.csproj), [package recipe](../../package.py), [manifest](../../thunderstore/manifest.json), [player guide](../../thunderstore/README.md), and [icon](../../thunderstore/icon.png).
- Source revision c0d40596809e646e3c42fd8f41a22cbcc5f67c6f. The package was built from an isolated clean revision against Steam build 27039786 and the BepInEx 5 loader.

## Verification

- Checked manifest, plugin name and version, archive member inventory, icon, README and license bytes.
- Compared the release DLL with the candidate. Managed signatures, method bodies, exception handlers, dependency references, and embedded resources matched after allowing for version metadata.
- The prior-version DLL loaded in the combined Human and Undead gameplay and Continue checks.
