# CurrencyStack for LocalExile

This repository contains the CurrencyStack mod for LocalExile. Its per-currency stack limits are configurable in the mod settings.

- Mod documentation: [`mods/currencystack/README.md`](mods/currencystack/README.md)
- Supported LocalExile releases: see [`mods/currencystack/mod.json`](mods/currencystack/mod.json)
- Browse index: [`mods.json`](mods.json)

To build the release package, use .NET 10 and a LocalExile source checkout:

```powershell
.\tools\build-release.ps1 currencystack -LocalExileRoot C:\path\to\LocalExile
```

The package is written to `out/`. No built DLLs are committed to this repository.
