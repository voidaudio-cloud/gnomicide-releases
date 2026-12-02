# Gnomicide releases

Public download mirror for **Gnomicide**, a Horde-side containment ledger for WoW Forever
(`Interface 16001`, client `1.60.1`).

The source repository is private. This repository carries **only release artifacts**:
`Gnomicide.exe`, `Gnomicide-<version>.zip` (addon only) and `SHA256SUMS`.

## Download

Pick the newest release on the right (or [all releases](../../releases)):

- **`Gnomicide.exe`** — Windows installer + tray sync. Unsigned build, so SmartScreen asks
  *More info → Run anyway* once.
- **`Gnomicide-<version>.zip`** — addon only, extract into `Interface\AddOns\`.
- **`SHA256SUMS`** — verify before running anything:

```powershell
Get-FileHash .\Gnomicide.exe -Algorithm SHA256
```

The same files are served at <https://gnomicide.itzkore.cz>.

## Install

1. Run `Gnomicide.exe`, click **Get started >**, then **Install & start sync**.
2. Log in on a **Horde** character, click **Seal Oath** on the HUD (or `/gnm wizard`).
3. `/gnm` opens the in-game War Room; play PvP and cases land automatically.

## Integrity

Every release is verified by the `verify-release` workflow in this repository: it downloads
the three assets from the release and checks them against `SHA256SUMS`, so a corrupted or
partial upload fails loudly.
