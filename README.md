<p align="center">
  <img src="assets/banners/hero-banner.png" alt="LIRIA NET Universal — Champagne Signature Community Edition" width="100%" />
</p>

<p align="center">
  <img src="assets/branding/liria-logo.png" alt="Logo oficial LIRIA NET" width="76" />
</p>

<h1 align="center">LIRIA NET Universal</h1>
<h3 align="center">Intelligent Connectivity · Champagne Signature Edition</h3>

<p align="center">
  <strong>Simplicidad por fuera. Ingeniería por dentro.</strong><br/>
  <code>v1.0.0-beta.2.2</code> · Community Pre-Release (Experimental Administration) · Windows 10 / 11 (x64) · Gratuito · Cero telemetría
</p>

<p align="center">
  <a href="https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.2/LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Setup_x64.exe"><strong>⬇ Descargar Windows Installer (.exe)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.2/LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Portable_x64.zip"><strong>⬇ Descargar Windows Portable (.zip)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/aliflz/LIRIA-NET-Universal/releases/tag/v1.0.0-beta.2.2">Notas de la Release</a>
  &nbsp;·&nbsp;
  <a href="README_EN.md">English Version</a>
</p>

---

## ¿Qué es LIRIA NET Universal?

**LIRIA NET Universal** es una aplicación de escritorio gratuita para Windows x64 diseñada para analizar, comprender y gestionar tu conectividad de red con claridad profesional y control transparente.

Funciona de forma independiente al fabricante del router o al operador de Internet mediante APIs nativas de Windows, protocolos estándar de red y adaptadores opcionales basados en capacidades reales. **No requiere Python, PowerShell adicional, cuentas obligatorias ni suscripciones.**

---

## Experiencia Visual — Champagne Signature

<p align="center">
  <img src="assets/demos/champagne-experience.gif" alt="Champagne Signature Experience" width="88%" />
</p>

- **6 Universos Visuales:** *Champagne Signature* (predeterminado), *Obsidian*, *Porcelain*, *Midnight*, *Amethyst* y *Jade*, con tipografía **Manrope** incluida y **Ambient Motion V2.0** acelerado por GPU (`Cinematic`, `Equilibrado`, `Rendimiento` y `Reducido`).

<p align="center">
  <img src="assets/demos/themes.gif" alt="Colección de 6 Temas" width="88%" />
</p>

---

## Características Principales

- **Diagnóstico Nativo Windows x64 (sin login en el router):** interfaces, rutas, ARP/NDP, Wi-Fi nativo (banda, canal, DFS, RSSI), latencia separada por capas (ICMP local/externo, jitter, pérdida, TCP, DNS UDP/53, TLS, HTTP), Path MTU Discovery, monitor de tráfico y evaluación de congestión/Bufferbloat.
- **SpeedTest Intelligence:** descubrimiento dinámico de servidores reales, selección automática o manual, favoritos, historial SQLite local, comparador A/B y velocímetro dinámico (`100–10000 Mbps`).
- **Gaming Intelligence:** evaluación objetiva de estabilidad de conexión para 16 títulos populares separando primer salto local frente a ruta externa.
- **Mi Red y Topología Interactiva:** mapa dinámico `Internet → Gateway → Interfaz → PC` e inventario combinado de vecinos y clientes activos.
- **Modo Protegido y Modo Administrador en 4 Capas:** inicio siempre en *Modo Protegido*; activación voluntaria de *Modo Administrador* con separación estricta frente a elevación Windows UAC bajo demanda y sesión del router.
- **Optimización Real Validada (Beta 2.2) y LIRIA Recovery Center:** cambio y restauración DNS IPv4 de Windows mediante UAC + 3 escrituras experimentales validadas físicamente para `ASKEY RTF8225VW` (*DNS Relay*, *Canal/Ancho Wi-Fi 2.4 GHz* y *DNS Pool DHCP #0 LAN* protegiendo `TEF_IPTV`), con respaldos persistentes automáticos (SQLite WAL + espejo JSON atómico) antes de cada cambio y restauración offline.

<p align="center">
  <img src="assets/demos/speedtest.gif" alt="Intelligent SpeedTest" width="48%" />
  &nbsp;
  <img src="assets/demos/administrator.gif" alt="Modo Administrador" width="48%" />
</p>

👉 Ver las **10 capturas reales completas y los 6 GIF demostrativos** en la [**Galería Oficial (`GALLERY.md`)**](GALLERY.md).

---

## Descarga e Instalación (Windows 10 / 11 x64)

No necesitas instalar Python, fuentes ni herramientas técnicas. Elige la opción que prefieras:

| Opción | Archivo | Recomendado para |
|---|---|---|
| **Windows Installer** | [`LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Setup_x64.exe`](https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.2/LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Setup_x64.exe) | Instalación tradicional con accesos directos en Menú Inicio y desinstalador limpio (usuario estándar, sin tocar tu red). |
| **Windows Portable** | [`LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Portable_x64.zip`](https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.2/LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Portable_x64.zip) | Descomprimir y ejecutar `LiriaNetUniversal.exe` directamente sin instalar. |

### Verificación de integridad y aviso sobre Windows SmartScreen
- Esta versión **Community Beta (Pre-release)** se distribuye **sin certificado comercial Authenticode**, por lo que Windows SmartScreen puede mostrar el aviso *"Editor desconocido"*.
- Nunca recomendamos desactivar Windows Defender ni SmartScreen. Puedes comprobar la integridad exacta de tu descarga comparando el `SHA-256` oficial publicado en [`SHA256SUMS.txt`](https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.2/SHA256SUMS.txt):
  ```powershell
  Get-FileHash .\LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Setup_x64.exe -Algorithm SHA256
  ```

---

## Modo Protegido y Modo Administrador

1. **Modo Protegido (siempre activo al iniciar):** permite diagnosticar toda tu red, medir velocidad, analizar DNS/MTU/NAT y recibir recomendaciones sin modificar ninguna configuración.
2. **Modo Administrador (voluntario):** se activa mediante el interruptor encima del perfil o en la sección *Administrador*. Separa 4 capas independientes: *Modo LIRIA NET*, *Elevación Windows UAC bajo demanda*, *Sesión autenticada del router* y *Autorizaciones de un solo uso*.
3. **Protecciones permanentes:** LIRIA NET nunca modifica automáticamente GPON, VLAN del operador, ACS/TR-069, VoIP, IPTV, firmware, restablecimiento de fábrica, credenciales administrativas, firewall global ni tu nombre/contraseña Wi-Fi.

---

## Compatibilidad de Routers

- **Modo Local Windows:** compatible con **cualquier router y operador** sin necesidad de credenciales. Optimización DNS IPv4 de Windows validada físicamente con elevación UAC bajo demanda y restauración estática/DHCP.
- **ASKEY RTF8225VW (`PE_g1.17_RTF_TEF004_V2.55`):** lectura autenticada y 3 escrituras experimentales verificadas en hardware físico real (*DNS Relay*, *Canal/Ancho Wi-Fi 2.4 GHz* y *DNS Pool DHCP #0 LAN* protegiendo `TEF_IPTV`). Banda Wi-Fi 5 GHz y otros firmwares/modelos permanecen pendientes de validación física independiente.
- **UPnP IGD / AVM FRITZ!Box (TR-064) / OpenWrt (LuCI):** soporte de lectura validado en laboratorio; pruebas comunitarias bienvenidas.

Consulta el detalle completo en [**`COMPATIBILITY.md`**](COMPATIBILITY.md).

---

## Privacidad y Seguridad

- **100 % Local-First:** tu historial y respaldos se guardan únicamente en `%LOCALAPPDATA%\LiriaNetUniversal`.
- **Cero telemetría, cero publicidad, sin cuentas obligatorias.**
- Credenciales opcionales de router únicamente en RAM o, bajo consentimiento explícito, en el Administrador de Credenciales de Windows (`LiriaNetUniversal.RouterAuth`) mediante backend nativo Win32 `advapi32.dll`.

Lee nuestra política completa en [**`PRIVACY.md`**](PRIVACY.md) y [**`SECURITY.md`**](SECURITY.md).

---

## Limitaciones Conocidas y Reportes de la Comunidad

Esta es una **Pre-release experimental (Community Beta)**. Consulta [**`KNOWN_LIMITATIONS.md`**](KNOWN_LIMITATIONS.md) y [**`CHANGELOG.md`**](CHANGELOG.md).

¿Encontraste un error o probaste un nuevo router? Abre un reporte en [**GitHub Issues**](https://github.com/aliflz/LIRIA-NET-Universal/issues/new/choose) utilizando nuestras plantillas. **Por tu seguridad, nunca compartas contraseñas, cookies, direcciones IP privadas identificables ni respaldos completos.**

---

## Licencia y Créditos

- **Licencia:** Software gratuito de código cerrado (Freeware) — consulta [**`LICENSE.md`**](LICENSE.md) y los avisos de componentes de terceros en [**`THIRD_PARTY_NOTICES.txt`**](THIRD_PARTY_NOTICES.txt).
- **Créditos:** Desarrollado por **LIRIA** (*LIRIA × EVE × Antigravity Engineering Team*).
