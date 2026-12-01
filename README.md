<p align="center">
  <img src="docs/header.jpg" alt="FogForge – custom icon packs for Dead by Daylight" width="100%">
</p>

<p align="center">
  <a href="https://github.com/DetainedStudio/FogForge/releases/latest/download/FogForge.Setup.exe"><img src="https://img.shields.io/badge/Download-FogForge%20Setup.exe-de262e?style=for-the-badge&logo=windows&logoColor=white" alt="Download FogForge Setup.exe" height="44"></a>
</p>

<p align="center">
  <a href="https://github.com/DetainedStudio/FogForge/releases/latest"><img src="https://img.shields.io/github/v/release/DetainedStudio/FogForge?style=flat-square&label=version&color=de262e" alt="Latest version"></a>
  <a href="https://github.com/DetainedStudio/FogForge/releases"><img src="https://img.shields.io/github/downloads/DetainedStudio/FogForge/total?style=flat-square&color=555&label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/languages-10-6e40c9?style=flat-square" alt="10 languages">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/DetainedStudio/FogForge?style=flat-square&color=2ea44f" alt="License"></a>
</p>

<p align="center">
  <b>Install, switch and remove custom icon packs for Dead by Daylight – with a single click.</b><br>
  Portraits, perks, powers, items, add-ons and offerings. Your original icons are always one click away.
</p>

---

## ⬇ Download

**[Download FogForge Setup.exe](https://github.com/DetainedStudio/FogForge/releases/latest/download/FogForge.Setup.exe)** – always the latest version.

1. Run **FogForge Setup.exe**. FogForge installs for your Windows user, so no administrator rights are needed, and it finds Dead by Daylight automatically.
2. Pick a pack on the left, click **Install** and then **Activate**. Keep Dead by Daylight closed while doing this.
3. Start the game and enjoy your new icons.

> If Windows shows *“Windows protected your PC”*, click **More info › Run anyway**. This happens with new programs that Windows doesn't know yet.

FogForge updates itself automatically, so you only have to download it once.

## 🎨 Icon packs

All packs are free and can be downloaded directly in FogForge. You can browse every icon before installing.

<table>
  <tr>
    <td align="center"><img src="docs/packs/Realistic.jpg" width="280" alt="Realistic"><br><b>Realistic</b></td>
    <td align="center"><img src="docs/packs/Cartoon.jpg" width="280" alt="Cartoon"><br><b>Cartoon</b></td>
    <td align="center"><img src="docs/packs/Comic.jpg" width="280" alt="Comic"><br><b>Comic</b></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/packs/Doodle.jpg" width="280" alt="Doodle"><br><b>Doodle</b></td>
    <td align="center"><img src="docs/packs/Bricks.jpg" width="280" alt="Bricks"><br><b>Bricks</b></td>
    <td align="center"><img src="docs/packs/Tarot.jpg" width="280" alt="Tarot"><br><b>Tarot</b></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/packs/Ukiyoe.jpg" width="280" alt="Ukiyoe"><br><b>Ukiyoe</b></td>
    <td align="center"><img src="docs/packs/Vintage.jpg" width="280" alt="Vintage"><br><b>Vintage</b></td>
    <td align="center"><img src="docs/packs/Y2K.jpg" width="280" alt="Y2K"><br><b>Y2K</b></td>
  </tr>
</table>

New packs and updates show up in FogForge automatically.

## ✨ Features

- **One-click packs** – activate a pack, switch to another one or go back to the original icons at any time.
- **Built-in pack store** – browse and download packs directly in the app. New and updated packs are marked.
- **Pack preview** – look at every icon of a pack before you install it, with search, Killer/Survivor filters and a before/after slider.
- **Mix packs** – take each category from a different pack, e.g. portraits from Cartoon and perks from Comic.
- **Pick single icons** – use individual icons from other packs, e.g. only your favourite killer.
- **Survives game updates** – if a Dead by Daylight update resets your icons, FogForge re-applies your pack with one click (or automatically).
- **Updates while active** – update a pack even while it's loaded in the game; FogForge unloads, updates and reloads it for you.
- **Choose what to change** – apply only the categories you want.
- **Make & share your own packs** – start from the Default pack, export as ZIP and send it to friends.
- **Automatic backups** – your original icons are saved before anything is replaced.
- **Automatic updates** – FogForge tells you when a new version is available and updates itself.
- **10 languages** – English, German, Spanish, French, Italian, Portuguese, Polish, Russian, Turkish and Dutch.

## 🔧 How it works

Dead by Daylight loads its menu icons from loose image files in

```
Dead by Daylight\DeadByDaylight\Content\UI\Icons
```

FogForge only replaces these image files and keeps a backup of the originals.
It **never modifies the game's .pak files** or any other game data.

Some icons (for example the offerings on the loading screen) are stored inside the game's .pak files and therefore can't be changed by FogForge.

To go back to the original icons, click **Unload** in FogForge.
To uninstall, open **Windows Settings › Apps › FogForge › Uninstall**. Your original icons are restored.

## 📋 Requirements

- Windows 10 or 11
- .NET Framework 4.5 or newer (already included in Windows)
- Dead by Daylight (Steam, Epic Games or Microsoft Store)

## ❤️ Support

FogForge and all packs are free. If you like them, you can support the project:

<p>
  <a href="https://www.paypal.com/donate/?hosted_button_id=BBTSNM3CWNY94"><img src="https://img.shields.io/badge/Donate-PayPal-ff5c8a?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal"></a>
</p>

---

<details>
<summary><b>For developers</b></summary>

### Building from source

FogForge is a C# WinForms app for .NET Framework 4.5. On Windows with the Windows SDK installed:

```powershell
./build.ps1          # builds out/FogForge.exe and out/FogForge Setup.exe
```

Releases are built automatically by GitHub Actions from this repository when a release is published (see [`.github/workflows/release.yml`](.github/workflows/release.yml)).

The packs are hosted separately in [fog-forge-packs](https://github.com/DetainedStudio/fog-forge-packs).

</details>

## ✍️ Code signing policy

Free code signing provided by [SignPath.io](https://signpath.io), certificate by [SignPath Foundation](https://signpath.org).
Details, team roles and what is signed: [Code signing policy](CODE_SIGNING.md).

## 🔒 Privacy

No account, no ads, no telemetry. This program will not transfer any personal information to other networked systems. It only contacts GitHub to check for updates and to download icon packs. See [PRIVACY.md](PRIVACY.md).

## 📄 License & disclaimer

FogForge is open source under the [MIT License](LICENSE).

FogForge is an unofficial fan tool and is not affiliated with or endorsed by Behaviour Interactive. Dead by Daylight and all related names are trademarks of Behaviour Interactive Inc. FogForge does not include or distribute any original game files – the **Default** pack is created on your own PC from your own game installation. All custom pack artwork is fan-made. Use at your own risk.
