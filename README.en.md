<p align="right">
  <a href="README.md">Español</a> &nbsp;·&nbsp; <strong>English</strong>
</p>

# Manuel Farías

**Cross-Platform Software Developer · IT Support & Microinformatics · Computer Engineering Student**

<p>
  <a href="https://www.linkedin.com/in/manuel-farias-ti/">
    <img src="https://img.shields.io/badge/LinkedIn-Manuel%20Far%C3%ADas-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/sponsors/supermafari007">
    <img src="https://img.shields.io/badge/GitHub%20Sponsors-Support-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" />
  </a>
  <img src="https://img.shields.io/badge/Location-Chile-1E293B?style=flat-square" alt="Chile" />
</p>

**Computer Engineering** student at **Universidad Autónoma de Chile**. I combine hands-on experience in **IT support and microinformatics** (since 2020) with **cross-platform software and systems tool development** across Windows, macOS, Linux, Android, and embedded/console platforms.

I focus on building practical, well-documented, and maintainable software — from native desktop applications and compilation pipelines to USB/network transfer protocols, integrity verification, and **CI/CD** release automation — with strong attention to **operational continuity, software quality (QA), and cybersecurity**.

---

## Featured software projects

### 1. Adventist Hymnal Modernization (*Himnario Adventista*)
*Cross-platform desktop application · Windows · macOS · Linux*

End-to-end modernization of a legacy Adobe Flash/AIR application that started as an Electron migration and evolved into native OS-integrated editions:

| Platform | Native stack | Architectures |
| :--- | :--- | :--- |
| **Windows** | `C#` · `.NET` · `WebView2` | Intel / AMD `x64` |
| **macOS** | `Swift` · `AppKit` · `WKWebView` | Intel & Apple Silicon |
| **Linux** | `Python` · `GTK 4` · `WebKitGTK` | `x86_64` & `ARM64` |

- Shared **HTML, CSS, and JavaScript** UI with native window, dialog, and filesystem integrations per OS.
- Distributed via **lightweight installers** decoupled from media assets.
- Cloud download of lyrics, audio, and video with **SHA-256** verification, self-repair, and installation failure recovery.
- Built-in updater backed by **GitHub Releases** with automatic platform and architecture selection.
- Automated build and test pipelines in **GitHub Actions** (installation checks, media playback, and cleanup).

> Source code is private. Public installers and documentation are available at **[Himnario-IASD-Actualizaciones](https://github.com/supermafari007/Himnario-IASD-Actualizaciones)** and **[Himnario-IASD-Recursos](https://github.com/supermafari007/Himnario-IASD-Recursos)**.

---

### 2. [3Dii-U Builder MOD](https://github.com/supermafari007/3Dii-U-Builder-MOD)
*Cross-platform recompilation & packaging suite · `Python` · `C/C++` · `EUPL-1.2`*

Community cross-platform fork of *3Dii U Builder* (built on *3dsrecomp*) that statically recompiles Nintendo 3DS titles to native Wii U PowerPC code, translates PICA200 graphics to GX2 shaders, and packages installable WUP titles.

- **Native cross-platform delivery (no Wine/Proton):** installers and portable builds for **Windows** (`.exe`/`.zip`), **macOS** Intel & Apple Silicon (`.dmg`/`.zip`), and **Linux** (`.deb`/`.zip`) with bundled toolchains (`devkitPPC`, `wut`, `CafeGLSL`).
- **Build engine optimizations:** object caching, parallel scheduling, persistent LRU shader cache, and configurable CPU performance profiles.
- **UX & integration:** 8-language UI with automatic OS locale detection, cross-platform auto-updater, and integrated console transfer workflows.

---

### 3. [Wii U Transfer Tools](https://github.com/supermafari007/WiiU-Transfer-Tools)
*Cross-platform client-server transfer & installation suite · `C++17` · Windows · Android · Wii U (Aroma) · `GPLv3`*

Multi-platform tool for streaming and installing WUP packages directly to USB storage or NAND with zero SD card space required.

- **Four transfer modes:** direct **USB storage** (`exFAT`, `FAT32`, `NTFS`, `FAT` with hot-plug), **Android via USB AOA** (*Android Open Accessory* without USB Debugging), **Wi-Fi/LAN network** (UDP discovery + manual IP), and **SD card**.
- **Safety & maintenance:** `title.tik` / `title.tmd` inspection for anti-brick protection, automatic bilingual UI (EN/ES), and an Aroma background auto-updater plugin connected to GitHub Releases.

---

### Other tools & prototypes
Alongside the projects above, I maintain desktop utilities such as **[StageManager](https://github.com/supermafari007/StageManager)** (`C#` for Windows) and build private prototypes for management workflows, UI, and databases using **Flutter, SQL, PostgreSQL, and Supabase**.

---

## Technical stack

| Area | Technologies & tools |
| :--- | :--- |
| **Languages** | `C++17`, `C#`, `Python`, `Swift`, `JavaScript`, `Dart`, `Java`, `SQL`, `Shell` |
| **Desktop & UI** | `.NET / WebView2`, `AppKit / WKWebView`, `GTK 4 / WebKitGTK`, `HTML / CSS`, `Flutter`, `Electron`, `Node.js` |
| **Systems & protocols** | `devkitPPC / wut`, native packaging (`.exe`, `.dmg`, `.deb`), `USB AOA / MTP`, `TCP/IP · UDP`, `SHA-256` verification |
| **Data & backend** | `PostgreSQL`, `Supabase`, relational `SQL` |
| **DevOps, QA & design** | `Git`, `GitHub`, `GitHub Actions (CI/CD)`, `GitHub Releases`, `Figma` |
| **IT support & infrastructure** | `Windows 10/11`, basic `Linux`, `LAN/Wi-Fi` networking (`IPv4`, `DNS/DHCP`), `Microsoft 365`, basic `Active Directory`, `AnyDesk / TeamViewer`, familiarity with `Jira Service Management` & `ServiceNow` |

---

## IT support & operations experience

- **Independent IT Support (2020–present):** user assistance, on-site and remote troubleshooting (`AnyDesk`, `TeamViewer`), solution documentation, and N1/N2 service desk workflows.
- **Systems & hardware:** Windows 10/11 installation and configuration, basic Linux administration, PC assembly, preventive maintenance, RAM/SSD upgrades, peripherals, printers, and AV equipment.
- **Networking:** LAN/Wi-Fi connectivity, IPv4/TCP-IP, DNS/DHCP, RJ-45 cabling, and basic router/access point setup.
- **Operations environments:** logistics and retail experience with inventory control, traceability, RF/PDA terminals, and WMS systems.

---

## Education & certifications

- **B.S. in Computer Engineering (*Ingeniería en Informática*)** — Universidad Autónoma de Chile *(2024–present)*
- **Google IT Support Professional Certificate** — Google / Coursera *(2026)*
- **IT Support Specialist Pathway** — Cisco Networking Academy *(2026)*
- **Junior Cybersecurity Analyst Career Path** — Cisco Networking Academy *(2026)*

---

## Career focus & contact

Focused on continuing to grow in **software development, IT support, and platform administration**, while deepening expertise in **QA, test automation, and cybersecurity**.

- **LinkedIn:** [linkedin.com/in/manuel-farias-ti](https://www.linkedin.com/in/manuel-farias-ti/)
- **GitHub Sponsors:** [github.com/sponsors/supermafari007](https://github.com/sponsors/supermafari007)
