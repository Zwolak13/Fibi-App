<div align="center">

<img src="assets/icon.png" alt="Fibi app icon" width="140" />

# Fibi

**A 3D cel-shaded desktop pet overlay for Windows and macOS.**

Three cats with their own personalities that walk around your screen, follow your cursor, and react to what you do on your computer.

[![Download Latest Release](https://img.shields.io/github/v/release/Zwolak13/Fibi-App?label=Download&style=for-the-badge&color=ff7aa8)](https://github.com/Zwolak13/Fibi-App/releases/latest)
![Platform](https://img.shields.io/badge/Windows%20%7C%20macOS-Electron%20%2B%20WebGL2-2f86c9?style=for-the-badge)

</div>

---

<p align="center">
  <img src="assets/preview-dark.png" alt="Fibi, Ozzy and Uliana on a dark desktop" width="49%" />
  <img src="assets/preview-light.png" alt="Fibi, Ozzy and Uliana reacting to music and hot CPU" width="49%" />
</p>

## Meet the Cats

Switch between them anytime from the tray menu. The tray icon updates automatically to match the active cat.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/fibi.png" width="96" alt="Fibi" /><br />
      <strong>Fibi</strong><br />
      <sub>Gentle, affectionate, loves belly rubs, purple headphones, and kneading her lavender blanket.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/ozzy.png" width="96" alt="Ozzy" /><br />
      <strong>Ozzy</strong><br />
      <sub>Grumpy Bengal-mix tomcat. Gaming headset, cardboard boxes, ice pack for hot CPUs, and occasional litterbox mischief.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/uliana.png" width="96" alt="Uliana" /><br />
      <strong>Uliana</strong><br />
      <sub>Energetic tortoiseshell Maine Coon. Kitty-ear headphones, heart sunglasses, soap bubble hops, and her pink feather wand.</sub>
    </td>
  </tr>
</table>

## Features

- **Custom 3D WebGL2 / GLSL engine:** sculpted cel-shaded meshes with procedural animations, unique anatomy, and coat patterns for each cat.
- **System reactions:** headphones when audio plays, cooling props when the CPU runs hot, late-night sleep masks, low-battery drowsiness, charging animations, and break reminders.
- **Window and desktop interactions:** riding dragged windows, batting minimized or closed windows, highlighting selected text, renaming files, copy/paste animations, and hopping across multiple monitors.
- **Game friendly:** automatically steps aside during fullscreen games or videos.
- **Signed auto-updates:** updates are verified with Ed25519 signatures before unpacking.

## Download & Install

Grab the installer from the **[Releases](https://github.com/Zwolak13/Fibi-App/releases/latest)** page:

| System | File |
|---|---|
| Windows 10 / 11 (x64) | `Fibi-Windows.exe` |
| macOS Apple Silicon (M1+) | `Fibi-Mac-arm64.dmg` |
| macOS Intel (x64) | `Fibi-Mac-x64.dmg` |

- **Windows:** if SmartScreen shows a warning, click **More info** and then **Run anyway**.
- **macOS:** drag Fibi into Applications and launch it. If macOS blocks it, open **System Settings -> Privacy & Security** and click **Open Anyway**. To enable click reactions, grant access under **Privacy & Security -> Accessibility**.

Future updates download and apply automatically. You do not need to download `fibi.paczka` manually.
