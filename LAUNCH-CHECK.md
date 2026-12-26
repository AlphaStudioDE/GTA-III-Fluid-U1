# GTA III on Fluid U1

This developer kit needs a separately built ARM64 engine and the classic PC game data. A different engine build requires a matching launcher profile from the maintainer. The Definitive Edition is incompatible.

## Verify the download

Download [GTA-III-Fluid-U1-developer-kit-r4.zip](https://github.com/AlphaStudioDE/GTA-III-Fluid-U1/releases/download/v0.1.0-lab/GTA-III-Fluid-U1-developer-kit-r4.zip) from the [release page](https://github.com/AlphaStudioDE/GTA-III-Fluid-U1/releases/tag/v0.1.0-lab). Run one of these commands from the download directory and compare the result with the SHA-256 below.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\GTA-III-Fluid-U1-developer-kit-r4.zip'
```

```sh
sha256sum 'GTA-III-Fluid-U1-developer-kit-r4.zip'
```

```text
9c3f822d3c4fbd9c4ef973a94ce9301d1dc49b58d382a2f77caeeccca4b8b5e3
```

## Before starting

Use a Fluid build with the matching Games adapter. The presence of the Games menu alone does not confirm compatibility. If the launcher does not recognize the folder, check the folder layout in the [setup guide](README.md) and confirm adapter support with the firmware maintainer. Keep the printer idle and leave the drive connected until Fluid returns.

The U1 integration tests used internal storage. Touchscreen registration from removable media, normal controller exit and save recovery still need a full test on the integrated firmware.
