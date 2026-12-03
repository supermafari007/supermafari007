<p align="right">
  <strong>Español</strong> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

# Manuel Farías

**Desarrollador de Software Multiplataforma · Soporte TI y Microinformática · Estudiante de Ingeniería en Informática**

<p>
  <a href="https://www.linkedin.com/in/manuel-farias-ti/">
    <img src="https://img.shields.io/badge/LinkedIn-Manuel%20Far%C3%ADas-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/sponsors/supermafari007">
    <img src="https://img.shields.io/badge/GitHub%20Sponsors-Apoyar-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" />
  </a>
  <img src="https://img.shields.io/badge/Ubicaci%C3%B3n-Chile-1E293B?style=flat-square" alt="Chile" />
</p>

Estudiante de **Ingeniería en Informática** en la **Universidad Autónoma de Chile**. Combino experiencia práctica en **soporte TI y microinformática** (desde 2020) con el **desarrollo de software multiplataforma y herramientas de sistemas** para Windows, macOS, Linux, Android y plataformas embebidas/consolas.

Me enfoco en construir soluciones prácticas, documentadas y mantenibles: desde aplicaciones de escritorio nativas y pipelines de compilación hasta protocolos de transferencia USB/red, validación de integridad y automatización de entregas con **CI/CD**, priorizando la **continuidad operativa, la calidad del software (QA) y la ciberseguridad**.

---

## Proyectos destacados de desarrollo

### 1. Modernización del Himnario Adventista
*Aplicación de escritorio multiplataforma · Windows · macOS · Linux*

Modernización integral de una aplicación heredada de Adobe Flash/AIR que comenzó como adaptación a Electron y evolucionó hacia ediciones nativas integradas con las bibliotecas de cada sistema operativo:

| Plataforma | Stack nativo | Arquitecturas |
| :--- | :--- | :--- |
| **Windows** | `C#` · `.NET` · `WebView2` | Intel / AMD `x64` |
| **macOS** | `Swift` · `AppKit` · `WKWebView` | Intel y Apple Silicon |
| **Linux** | `Python` · `GTK 4` · `WebKitGTK` | `x86_64` y `ARM64` |

- Interfaz común en **HTML, CSS y JavaScript** con integraciones nativas de ventanas, diálogos y sistema de archivos.
- Distribución mediante **instaladores ligeros** desacoplados del contenido multimedia.
- Descarga de letras, audio y video desde la nube con verificación **SHA-256**, reparación automática y recuperación ante fallos.
- Auto-actualizador conectado a **GitHub Releases** con detección automática de plataforma y arquitectura.
- Pipelines de compilación y pruebas automatizadas en **GitHub Actions** (instalación, reproducción multimedia y limpieza de datos).

> Código fuente privado. Descargas y documentación pública disponibles en **[Himnario-IASD-Actualizaciones](https://github.com/supermafari007/Himnario-IASD-Actualizaciones)** y **[Himnario-IASD-Recursos](https://github.com/supermafari007/Himnario-IASD-Recursos)**.

---

### 2. [3Dii-U Builder MOD](https://github.com/supermafari007/3Dii-U-Builder-MOD)
*Suite multiplataforma de recompilación y empaquetado · `Python` · `C/C++` · `EUPL-1.2`*

Fork comunitario multiplataforma de *3Dii U Builder* (basado en *3dsrecomp*) para recompilación estática de juegos de Nintendo 3DS a código PowerPC nativo de Wii U, traducción de gráficos PICA200 a shaders GX2 y empaquetado instalable (WUP).

- **Distribución nativa sin Wine/Proton:** instaladores y paquetes portables para **Windows** (`.exe`/`.zip`), **macOS** Intel y Apple Silicon (`.dmg`/`.zip`) y **Linux** (`.deb`/`.zip`) con toolchains integrados (`devkitPPC`, `wut`, `CafeGLSL`).
- **Optimización del motor de compilación:** caché de objetos, planificación paralela, caché LRU persistente de shaders y perfiles de rendimiento de CPU.
- **Experiencia de usuario e integración:** interfaz en 8 idiomas con detección automática del sistema, auto-actualizador multiplataforma e integración directa de transferencias hacia la consola.

---

### 3. [Wii U Transfer Tools](https://github.com/supermafari007/WiiU-Transfer-Tools)
*Sistema cliente-servidor de transferencia e instalación · `C++17` · Windows · Android · Wii U (Aroma) · `GPLv3`*

Herramienta multiplataforma para transferir e instalar paquetes WUP directamente hacia almacenamiento USB o NAND sin requerir espacio libre en la tarjeta SD.

- **Cuatro modos de transferencia:** almacenamiento **USB** (`exFAT`, `FAT32`, `NTFS`, `FAT` con *hot-plug*), **Android vía USB AOA** (*Android Open Accessory* sin depuración USB), **red local Wi-Fi/LAN** (descubrimiento UDP e IP manual) y tarjeta **SD**.
- **Seguridad y mantenimiento:** validación de `title.tik` y `title.tmd` para protección anti-brick, interfaz bilingüe automática (ES/EN) y plugin en segundo plano para auto-actualización desde GitHub Releases en entorno Aroma.

---

### Otros desarrollos y prototipos
Además de los proyectos anteriores, mantengo utilidades de escritorio como **[StageManager](https://github.com/supermafari007/StageManager)** (`C#` para Windows) y desarrollo prototipos privados de gestión, interfaces y bases de datos con **Flutter, SQL, PostgreSQL y Supabase**.

---

## Stack técnico

| Área | Tecnologías y herramientas |
| :--- | :--- |
| **Lenguajes** | `C++17`, `C#`, `Python`, `Swift`, `JavaScript`, `Dart`, `Java`, `SQL`, `Shell` |
| **Escritorio y UI** | `.NET / WebView2`, `AppKit / WKWebView`, `GTK 4 / WebKitGTK`, `HTML / CSS`, `Flutter`, `Electron`, `Node.js` |
| **Sistemas y protocolos** | `devkitPPC / wut`, empaquetado nativo (`.exe`, `.dmg`, `.deb`), `USB AOA / MTP`, `TCP/IP · UDP`, validación `SHA-256` |
| **Datos y backend** | `PostgreSQL`, `Supabase`, modelado relacional `SQL` |
| **DevOps, QA y diseño** | `Git`, `GitHub`, `GitHub Actions (CI/CD)`, `GitHub Releases`, `Figma` |
| **Soporte TI e infraestructura** | `Windows 10/11`, `Linux` básico, redes `LAN/Wi-Fi` (`IPv4`, `DNS/DHCP`), `Microsoft 365`, `Active Directory` básico, `AnyDesk / TeamViewer`, nociones de `Jira Service Management` y `ServiceNow` |

---

## Experiencia en soporte TI y operaciones

- **Soporte técnico independiente (2020–actualidad):** atención a usuarios, diagnóstico y resolución de incidencias presenciales y remotas (`AnyDesk`, `TeamViewer`), documentación de soluciones y procesos de mesa de ayuda N1/N2.
- **Sistemas y hardware:** instalación y configuración de Windows 10/11, conocimientos básicos de Linux, ensamblaje, mantenimiento preventivo, ampliaciones de RAM/SSD, periféricos, impresoras y equipamiento audiovisual.
- **Redes:** conectividad LAN/Wi-Fi, IPv4/TCP-IP, DNS/DHCP, cableado RJ-45 y configuración básica de routers y puntos de acceso.
- **Entornos operativos:** experiencia en logística y retail con control de inventarios, trazabilidad, terminales RF/PDA y sistemas WMS.

---

## Formación y certificaciones

- **Ingeniería en Informática** — Universidad Autónoma de Chile *(2024–actualidad)*
- **Google IT Support Professional Certificate** — Google / Coursera *(2026)*
- **IT Support Specialist Pathway** — Cisco Networking Academy *(2026)*
- **Junior Cybersecurity Analyst Career Path** — Cisco Networking Academy *(2026)*

---

## Enfoque profesional y contacto

Busco seguir creciendo en **desarrollo de software, soporte TI y administración de plataformas**, profundizando en **QA, automatización de pruebas y ciberseguridad**.

- **LinkedIn:** [linkedin.com/in/manuel-farias-ti](https://www.linkedin.com/in/manuel-farias-ti/)
- **GitHub Sponsors:** [github.com/sponsors/supermafari007](https://github.com/sponsors/supermafari007)
