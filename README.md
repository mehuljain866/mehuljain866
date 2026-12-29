<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/profile/hero-dark.svg">
    <img src="assets/profile/hero-light.svg" width="100%" alt="Mehul Jain: Building useful software and hardware, one experiment at a time. Student developer, maker, and open-source builder based in India.">
  </picture>
</p>

Hey, I'm **Mehul Jain**, a student developer and maker based in India. I build practical software, hardware, and systems projects across self-hosted tools, embedded Linux, Android workflows, retro handhelds, automation, and creative utilities.

I like taking an idea apart, understanding how it actually works under the hood, and turning it into something usable.

---

## Featured projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/mehuljain866/Pixel-NAS">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/profile/card-pixel-nas-dark.svg">
          <img src="assets/profile/card-pixel-nas-light.svg" width="100%" alt="01 Pixel-NAS: No-root Google Photos backup bridge for stock Pixel 1-5 phones using Resilio Sync and a Termux V4 55 GiB storage guard. 115,138 items archived.">
        </picture>
      </a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/mehuljain866/Project-Arcadia">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/profile/card-arcadia-dark.svg">
          <img src="assets/profile/card-arcadia-light.svg" width="100%" alt="02 Project Arcadia: 640x480 Linux handheld OS for R36S clones. Release v2.1.6, hardware-tested on HiChip E3100 (v2.1.5), A33 and RK3326 overlays pending real hardware tests.">
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/mehuljain866/BitStream">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/profile/card-bitstream-dark.svg">
          <img src="assets/profile/card-bitstream-light.svg" width="100%" alt="03 BitStream: Experimental desktop utility storing unencrypted ZIP payloads inside lossless FFV1 video frames or LSB cover-video steganography with SHA-256 checks.">
        </picture>
      </a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/mehuljain866/redspindle">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/profile/card-redspindle-dark.svg">
          <img src="assets/profile/card-redspindle-light.svg" width="100%" alt="04 RedSpindle: Offline-first Spotify library utility with ID3v2/TPE2 tag repair, timestamped lyrics, and CD-burn folder prep with 300 DPI printable disc artwork.">
        </picture>
      </a>
    </td>
  </tr>
</table>

### 01. [Pixel-NAS](https://github.com/mehuljain866/Pixel-NAS) ([site](https://mehuljain866.github.io/Pixel-NAS/))
A no-root backup bridge built around stock Google Pixel 1 through Pixel 5 phones (no custom kernel, bootloader unlock, or Magisk). Phones and PCs push media over receive-only Resilio Sync into the Pixel buffer, where Google Photos handles uploads under each device's legacy tier (Pixel 1 Original Quality, Pixel 2 to 5 Storage Saver). A Termux V4 dashboard (`node:sqlite`, `fs.statfs`) monitors battery and disk space with a 48 GiB warning, a latched 55 GiB stop request, and manual resume below 50 GiB.
- **Scale & status:** 115,138 photos and videos (~1.8 to 2.2 TB active archive, updated 28 Dec 2026). Cloud confirmation stays operator-attested, and it is meant to sit alongside independent 3-2-1 backups rather than replace them.
- **Stack:** JavaScript, TypeScript, Node.js, Next.js, React, Express, Tailwind CSS, SQLite, Shell, Termux.

### 02. [Project Arcadia](https://github.com/mehuljain866/Project-Arcadia) ([site](https://mehuljain866.github.io/Project-Arcadia/))
An open-source Linux operating environment for affordable retro handhelds, built around a pure-C 640x480 `/dev/fb0` frontend, custom themes, emulation up to PlayStation 1, a Java ME runtime, offline `.arcweb` browsing, music/photo/video playback, a lightweight Task Manager, USB XInput/display utilities, and a portable Windows Manager (`v2.1.6.1`).
- **Release:** [`v2.1.6`](https://github.com/mehuljain866/Project-Arcadia/releases/tag/v2.1.6). Per-device ports are kept separate because display panels, input maps, audio codecs, and power drivers are not interchangeable across SoCs.
- **Stack:** C, C++, C# (WinForms / .NET Framework), Shell, PowerShell, Zig (cross-compilation toolchain), JSON.

| Target hardware | SoC / Arch / RAM | Install model | Current status |
| :--- | :--- | :--- | :--- |
| R36S V2.7 clone (`HC16E3100V20`) | HiChip E3100 / `mipsel` / 128 MB | Full OS image | Hardware-tested (`v2.1.5`) |
| R36S clone (`GA36-MB V1.0 / V1.2`) | Allwinner A33 / `armv7hf` / 512 MB | Userspace overlay | VM-verified, physical test pending |
| R36S (`R36S-V12`, panels 0-5), R36H | Rockchip RK3326 / `aarch64` / 1 GB | Userspace overlay | Experimental, physical test pending |
| RK3566 handhelds | Rockchip RK3566 / `aarch64` / 1-2 GB | Not started | Planned |

See [`ports/README.md`](https://github.com/mehuljain866/Project-Arcadia/blob/main/ports/README.md) for the current support matrix.

### 03. [BitStream](https://github.com/mehuljain866/BitStream) (`v1.0.0`)
An experimental desktop utility that packs files and folders into a ZIP archive inside a 50-byte `BSTREAM1` container, then writes it into lossless FFV1 `.avi` frames (RGB mode) or cover-video least-significant bits (steganography mode). Validates container integrity with SHA-256 readback, `zipfile.testzip()` CRC checks, path-traversal guards, and a 20 GiB extraction cap.
- **Boundaries:** `BSTREAM1` is **not encrypted**, and LSB payloads can break under lossy re-encoding. Do not treat output videos as your only backup.
- **Stack:** Python, PySide6, OpenCV, FFmpeg / FFV1, NumPy, PyInstaller.

### 04. [RedSpindle](https://github.com/mehuljain866/redspindle) (`v2.2.3`)
An offline-first Spotify track and playlist utility with parallel downloads (`mp3`, `m4a`, `flac`, `opus`, `wav`), ID3v2 / `TPE2` / `aART` metadata repair, timestamped `.lrc` and embedded lyrics, bitrate analysis, and CD-burn folder preparation with 300 DPI printable disc artwork.
- **Boundary:** Prepares disc-ready folders, playlists, and printable artwork. It does not directly burn physical discs or write raw ISO images.
- **Stack:** Python, CustomTkinter, `yt-dlp`, `mutagen`, Pillow, Pygame, OpenCV, Shell.

---

## Recognition

- **IIT Kharagpur:** 5th Place out of 5,000 participants
- **IIT Guwahati:** 1st Place
- **Evotech:** 1st Prize, Open Category / Open Challenge

---

## Tools & interests

| Area | What I work with and explore |
| :--- | :--- |
| **Languages** | C, C++, C#, Python, JavaScript / TypeScript, Shell, PowerShell |
| **Build & tooling** | Zig (cross-compilation), Node.js, Next.js, React, Express, Tailwind CSS, PySide6, CustomTkinter, OpenCV, FFmpeg, Playwright |
| **Systems & hardware** | Linux, embedded Linux, Android, Termux, Arduino, ESP32, sensors, motor drivers, robotics and autonomous navigation, retro handhelds |
| **Interests** | Self-hosting, storage and backup workflows, automation, AI and LLMs, creative coding, photography, image processing, video editing |

---

## Connect

- **GitHub:** [github.com/mehuljain866](https://github.com/mehuljain866)
- **LinkedIn:** [linkedin.com/in/mehul-jain-9ba9a1361](https://www.linkedin.com/in/mehul-jain-9ba9a1361/)
- **Instagram:** [@mehulcaptures866](https://www.instagram.com/mehulcaptures866/)

<!--
Add these once confirmed (keep hidden until supplied so no dead placeholders appear publicly):
- **Devpost:** [your-devpost-url]
- **X:** [your-x-url]
-->
