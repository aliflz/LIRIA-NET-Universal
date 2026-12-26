# COMPATIBILITY.md — Matriz Honesta de Compatibilidad (LIRIA NET Universal V1.0.0-beta.2.1)

LIRIA NET Universal distingue explícitamente cuatro niveles de evidencia: **Prueba sintética**, **Prueba de laboratorio**, **Prueba en máquina virtual** y **Validación en hardware real**. Nunca se extiende automáticamente la validación de un modelo a toda una marca.

---

## 1. Sistema Operativo
- **Windows 10 / Windows 11 (x64)** con privilegios de usuario estándar (sin requerir ejecución permanente como administrador).
- **Aislamiento total:** coexiste con otras instalaciones usando `%LOCALAPPDATA%\LiriaNetUniversal` y `%LOCALAPPDATA%\Programs\LiriaNetUniversal`.

---

## 2. Operaciones Locales Windows

| Capacidad | Lectura | Escritura | Nivel de Validación | Estado / Limitación |
|---|---|---|---|---|
| Diagnóstico nativo Windows (IP Helper, Wi-Fi, rutas, ARP/NDP, ICMP/TCP/DNS/TLS/HTTP, Path MTU, Tráfico) | Disponible | N/A | **Validación en hardware real** | Operativo 100 % sin login de router ni privilegios elevados. |
| Speed Test multi-servidor y Cloudflare Anycast + Bufferbloat | Disponible | N/A | **Validación en hardware real** | Operativo con historial y comparador A/B. |
| Benchmark DNS UDP/53 + Inspector DNS Windows (DHCP/Estático/NRPT/VPN) | Disponible | N/A | **Validación en hardware real** | Operativo; respeta filtros de seguridad (Quad9/OpenDNS/AdGuard). |
| Planes DNS IPv4 firmados SHA-256 + LIRIA Recovery Center (SQLite WAL + JSON) | Disponible | Simulación verificada | **Prueba de laboratorio** | `LIVE_WINDOWS_DNS_WRITE_ENABLED = False` por defecto hasta validación en VM Windows limpia o prueba física guiada. |
| MTU / TCP-IP / Offloads / Registro | Solo lectura | Bloqueada | **Validación en hardware real** | Solo diagnóstico; reconoce PPPoE 1500/1492 como normal sin mutar MTU. |

---

## 3. Compatibilidad de Routers (Lectura vs Contratos de Escritura)

| Fabricante / Familia | Modelo / Firmware | Lectura | Escritura | Nivel de Validación | Limitaciones |
|---|---|---|---|---|---|
| **Genérico (cualquier router)** | Estándar / UPnP IGD v1/v2 + HTTP Probe | Sí (Local + UPnP si activo) | Bloqueada | Prueba de laboratorio | Si UPnP está inactivo, opera íntegramente en modo local Windows. |
| **ASKEY** | **RTF8225VW** (`rbr4.0`) | **Verificado en hardware real** (identificación, HTTPS opcional, WAN, CG-NAT, GPON, hosts LAN, estadísticas) | Contratos candidatos (`cbSetDnsRelayServer`, `cbSetWifi`, `cbSetDhcpv4ServerPool`) **bloqueados** (`enabled_for_live_write=False`) | Lectura: **Hardware real** · Contratos escritura: **Laboratorio** | Validación física limitada al equipo RTF8225VW probado; escrituras físicas bloqueadas hasta prueba controlada y autorizada. |
| **AVM FRITZ!Box** | FRITZ!OS (TR-064 SOAP + Digest) | Sí (Laboratorio) | Bloqueada | Prueba de laboratorio | Pendiente validación en hardware físico FRITZ!Box. |
| **OpenWrt** | OpenWrt / LuCI JSON-RPC | Sí (Laboratorio) | Bloqueada | Prueba de laboratorio | Requiere `luci-mod-rpc`; pendiente validación en VM/hardware real. |
| **TP-Link / ASUS / Netgear / D-Link / ONT ISP** | Firmware stock / ISP | Local + UPnP condicional | Bloqueada | Detectable / Lectura estándar | Panel oficial accesible en navegador; modo local Windows siempre activo. |
