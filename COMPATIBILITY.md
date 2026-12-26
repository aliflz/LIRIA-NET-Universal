# COMPATIBILITY.md — Matriz Honesta de Compatibilidad (LIRIA NET Universal V1.0.0-beta.2.2)

LIRIA NET Universal distingue explícitamente cuatro niveles de evidencia: **Prueba sintética**, **Prueba de laboratorio**, **Prueba en máquina virtual** y **Validación en hardware real**. Nunca se extiende automáticamente la validación de un modelo a toda una marca.

---

## 1. Sistema Operativo
- **Windows 10 / Windows 11 (x64)** con privilegios de usuario estándar (solicita elevación UAC bajo demanda únicamente para escrituras DNS IPv4 autorizadas).
- **Aislamiento total:** coexiste con otras instalaciones usando `%LOCALAPPDATA%\LiriaNetUniversal` y `%LOCALAPPDATA%\Programs\LiriaNetUniversal`.

---

## 2. Operaciones Locales Windows

| Capacidad | Lectura | Escritura | Nivel de Validación | Estado / Limitación |
|---|---|---|---|---|
| Diagnóstico nativo Windows (IP Helper, Wi-Fi, rutas, ARP/NDP, ICMP/TCP/DNS/TLS/HTTP, Path MTU, Tráfico) | Disponible | N/A | **Validación en hardware real** | Operativo 100 % sin login de router ni privilegios elevados. |
| Speed Test multi-servidor y Cloudflare Anycast + Bufferbloat | Disponible | N/A | **Validación en hardware real** | Operativo con historial y comparador A/B. |
| Benchmark DNS UDP/53 + Inspector DNS Windows (DHCP/Estático/NRPT/VPN) | Disponible | N/A | **Validación en hardware real** | Operativo; respeta filtros de seguridad (Quad9/OpenDNS/AdGuard). |
| Optimización DNS IPv4 en Windows (planes SHA-256 + UAC + LIRIA Recovery Center) | Disponible | **Habilitada (validada físicamente)** | **Validación en hardware real** | Validado sobre `Ethernet` Windows x64: DHCP→Cloudflare→Quad9→restauración estática→restauración DHCP con IPv6 y demás adaptadores intactos. Requiere Modo Administrador + confirmación + UAC. |
| MTU / TCP-IP / Offloads / Registro | Solo lectura | Bloqueada | **Validación en hardware real** | Solo diagnóstico; reconoce PPPoE 1500/1492 como normal sin mutar MTU. |

---

## 3. Compatibilidad de Routers (Lectura vs Contratos de Escritura)

| Fabricante / Familia | Modelo / Firmware | Lectura | Escritura | Nivel de Validación | Limitaciones |
|---|---|---|---|---|---|
| **Genérico (cualquier router)** | Estándar / UPnP IGD v1/v2 + HTTP Probe | Sí (Local + UPnP si activo) | Bloqueada | Prueba de laboratorio | Si UPnP está inactivo, opera íntegramente en modo local Windows. |
| **ASKEY** | **RTF8225VW** (`PE_g1.17_RTF_TEF004_V2.55` / `rbr4.0`) | **Verificado en hardware real** (identificación, HTTPS opcional, WAN, CG-NAT, GPON, hosts LAN, estadísticas, DNS Relay, Wi-Fi, DHCP Pool #0) | **Experimental validada (3 contratos):** DNS Relay (`cbSetDnsRelayServer.xml`), Canal/Ancho Wi-Fi **2.4 GHz** (`cbSetWifi.xml`) y DNS Pool DHCP #0 LAN (`cbSetDhcpv4ServerPool.xml`, `ipv4_dns_addr_0/1`, omite `TEF_IPTV`). **Pendiente:** Wi-Fi 5 GHz. **Bloqueado:** Tier C (QoS, GPON, VLAN, VoIP, IPTV, ACS, firmware, reset). | Lectura + DNS Relay + Wi-Fi 2.4 GHz + DHCP Pool #0 LAN DNS: **Hardware real** · Wi-Fi 5 GHz: **Pendiente de validación física** | Validación física circunscrita exclusivamente al modelo/firmware RTF8225VW (`PE_g1.17_RTF_TEF004_V2.55`) probado; jamás se extiende automáticamente a otros ASKEY ni a banda 5 GHz. Requiere Modo Administrador + Sesión Router + Confirmación individual. |
| **AVM FRITZ!Box** | FRITZ!OS (TR-064 SOAP + Digest) | Sí (Laboratorio) | Bloqueada | Prueba de laboratorio | Pendiente validación en hardware físico FRITZ!Box. |
| **OpenWrt** | OpenWrt / LuCI JSON-RPC | Sí (Laboratorio) | Bloqueada | Prueba de laboratorio | Requiere `luci-mod-rpc`; pendiente validación en VM/hardware real. |
| **TP-Link / ASUS / Netgear / D-Link / ONT ISP** | Firmware stock / ISP | Local + UPnP condicional | Bloqueada | Detectable / Lectura estándar | Panel oficial accesible en navegador; modo local Windows siempre activo. |
