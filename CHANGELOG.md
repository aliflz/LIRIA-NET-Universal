# Changelog — LIRIA NET Universal

## [1.0.0-beta.2.2] — 2026-12-26 (Champagne Signature — Experimental Administration Update)
### Validado físicamente y habilitado
- **Optimización Real de DNS IPv4 en Windows (`LIVE_WINDOWS_DNS_WRITE_ENABLED = True`):** validada físicamente sobre Windows x64 (`Ethernet`) con elevación UAC bajo demanda (`--elevated-dns-worker` fast-path sin carga de Qt), verificación nativa vía `Get-DnsClientServerAddress` + `WindowsDnsInspector` + resolución UDP/53 (`8.29 ms`), preservación de IPv6 y adaptadores no objetivo, restauración estática (`9.9.9.9 -> 1.1.1.1`) y restauración exacta a `DHCP automático` vía **LIRIA Recovery Center**.
- **Administración Experimental Validada en Router ASKEY `RTF8225VW` (`PE_g1.17_RTF_TEF004_V2.55`):**
  - **DNS Relay (`cbSetDnsRelayServer.xml` / `cbGetDnsRelayServer.xml`):** parser XML corregido para etiqueta `<rtm_cfg_dns_relay>`, validado físicamente con CSRF `sessionKey`, lectura posterior independiente (`0.0.0.0 -> 1.1.1.1`) y restauración verificada (`1.1.1.1 -> 0.0.0.0`).
  - **Canal y Ancho Wi-Fi 2.4 GHz (`cbSetWifi.xml` / `cbGetWifi.xml`):** validado físicamente en banda **2.4 GHz** por Ethernet con preservación de parámetros de radio, lectura posterior independiente y restauración verificada (jamás altera SSID, contraseña ni seguridad inalámbrica; **banda 5 GHz** separada explícitamente como pendiente de validación física independiente).
  - **DHCP Pool #0 LAN DNS (`cbSetDhcpv4ServerPool.xml` / `cbGetDhcpv4ServerPool.xml`):** identificado el esquema XML real (`ipv4_dns_addr_0` / `ipv4_dns_addr_1`, `rtm_cfg_dhcpv4_svr_pool_id=0` separado de `TEF_IPTV`), validado físicamente con escritura `1.1.1.1 / 1.0.0.1`, lectura posterior independiente, preservación verificada de rango/máscara/gateway/lease y `TEF_IPTV`, restauración exacta y resolución DNS en vivo (`6.05 ms`).
- **Integración UI, Capacidades en Español, Perfiles y Recovery Center:** coherencia completa en **Avanzado → General y Capacidades** (estados traducidos al español con semántica verde/ámbar/neutro, indicador selectivo de escrituras, separación Wi-Fi 2.4 GHz vs 5 GHz y sincronización en vivo con sesión/Modo Administrador), controles validados en **Avanzado → Router y Compatibilidad**, botón directo de aplicación DNS en **Inicio**, respaldos persistentes previos a la escritura en **LIRIA Recovery Center** (SQLite WAL + JSON atómico) y advertencia experimental exacta (Sección 12).
- **Correcciones reales de usabilidad y empaquetado:**
  - Corregido `LiriaCheckBox` y el interruptor **«Recordar en Windows Credential Manager»** en `SettingsPage.qml` (`setRememberActiveRouterCredentials` funciona tanto antes como después de iniciar sesión y confirma el guardado/borrado).
  - Implementado backend nativo Win32 **`advapi32.dll`** (`CredWriteW` / `CredReadW` / `CredDeleteW` / `CredFree`) en `guards.py` (inmune al fallo de `win32ctypes` bajo PyInstaller `FrozenImporter`) con autodiagnóstico `--verify-vault` verificado directamente en el ejecutable congelado.
  - Corregido `sys.path` en `--elevated-dns-worker` y añadido fast-path sin importar PySide6 para elevación UAC instantánea.

### Pruebas y Calidad
- Suite ampliada a **114 pruebas `pytest`** (`114/114` aprobadas, `0` advertencias QML), `ruff=0`, `mypy=0` (59 archivos), `bandit=0`, `pip-audit=0`, auditoría de privacidad `0` hallazgos e integridad de LIRIA NET Personal `3,921/3,921` intacta.

---

## [1.0.0-beta.2.1] — 2026-12-26 (Champagne Signature — Intelligent Administration & Community Release)
### Añadido
- **Autoridad Administrativa Centralizada (`AdminAuthorityController`):** única fuente de verdad en el backend separando las 4 capas independientes (Modo Protegido, Modo Administrador LIRIA, Elevación Windows UAC y Sesión del Router), con tokens temporales de un solo uso vinculados a `(operation_id, plan_fingerprint)` y revocación limpia sin cerrar la sesión de lectura del router.
- **Registro Universal de Capacidades Extendido:** niveles explícitos de evidencia (`Prueba sintética`, `Prueba de laboratorio`, `Prueba en máquina virtual`, `Validación en hardware real`) y estados diferenciados (`READ_ONLY_AVAILABLE`, `VALIDATED_WRITE_AVAILABLE`, `ELEVATION_REQUIRED`, `AUTHORIZATION_REQUIRED`, `PENDING_VALIDATION`, `SECURITY_BLOCKED`).
- **Administración DNS Windows Avanzada:** soporte tipado para `windows.dns.set_ipv4`, `windows.dns.restore_ipv4` y `windows.dns.set_dhcp` con comandos `netsh.exe` sin shell por índice numérico de interfaz, guardia contra degradación de DNS con filtrado de seguridad (Quad9/OpenDNS/AdGuard), invalidación de plan por cambio de gateway/router/interfaz/drift externo, verificación de adaptadores no objetivo, exclusión mutua y rollback automático ante fallo o degradación severa (`LIVE_WINDOWS_DNS_WRITE_ENABLED = False` por seguridad hasta validación en VM limpia).
- **Contratos de Escritura de Routers (`RouterWriteContractRegistry`):** esquema tipado con validadores estrictos, bloqueo permanente de dominios críticos (WAN, VLAN, GPON, VoIP, IPTV, ACS/TR-069, firewall, credenciales, firmware, factory reset), resolución segura ante timeouts (`resolve_timeout_uncertainty`, sin reintentos ciegos) y contratos candidatos ASKEY rbr4.0 (`cbSetDnsRelayServer.xml`, `cbSetWifi.xml`, `cbSetDhcpv4ServerPool.xml`) registrados en laboratorio con escritura física bloqueada.
- **Diagnóstico Basado en Evidencia Wi-Fi, QoS/SQM y MTU PPPoE (`wifi_qos.py`):** detección de canales DFS, señal/RSSI, bufferbloat bajo carga y reconocimiento de MTU 1500 / Path MTU 1492 como PPPoE normal en solo lectura.
- **Orquestador Inteligente de Perfiles (`ProfileAutomationOrchestrator`):** debounce, enfriamiento anti-oscilación, distinción entre perfil seleccionado y aplicado, y 14+ estados visibles honestos (nunca muestra *"Optimización completada"* para una simulación).
- **Pipeline Reproducible de Firma Authenticode (`scripts/signing/sign_release.ps1` y `verify_signature.ps1`):** soporte para `signtool.exe` y SSL.com eSigner Cloud HSM con SHA-256 + RFC 3161 (artefactos Beta 2.1 declarados honestamente como candidatos sin firma hasta adquisición de certificado).
- **Reorganización Profesional (Sección 43) y Documentación Completa:** archivado de informes y releases históricas en `archive/`, creación de `ARCHITECTURE.md`, `PROJECT_INDEX.md`, `docs/learning/LIRIA_NET_UNIVERSAL_TECHNICAL_LEARNING_GUIDE.md`, `docs/manuals/BUILD_SIGN_RELEASE_MANUAL.md` y `docs/manuals/USER_GUIDE.md`.

### Pruebas y Calidad
- Suite ampliada a **106 pruebas `pytest`** (`106/106` aprobadas, `0` advertencias QML/Python), `ruff=0`, `mypy=0` (59 archivos), `bandit=0`, `pip-audit=0` CVEs, auditoría de privacidad `0` hallazgos e integridad de LIRIA NET Personal `3,921/3,921` intacta.

---

## [1.0.0-beta.2] — 2026-12-25 (Champagne Signature Edition)
- Identidad visual **Champagne Signature** predeterminada en instalaciones nuevas + **Ambient Motion V2.0** adaptado a los 6 temas.
- Nueva 8.ª sección independiente **Administrador** + interruptor global encima del perfil en la barra lateral + correcciones visuales Beta 1.1 (`98/98` pruebas).

## [1.0.0-beta.1.1] — 2026-12-25 (Regression Hotfix)
- Corregidos `AttributeError` en `networkState` y `recoveryRecords`, verificación real de contenido QML (`95/95` pruebas) y empaquetado Beta 1.1.

## [1.0.0-beta.1] — 2026-12-25 (Intelligent Connectivity)
- DNS Intelligence Engine UDP/53, `WindowsDnsInspector`, `OptimizationPlan` firmado SHA-256 y **LIRIA Recovery Center** (`92/92` pruebas).

## [1.0.0-alpha.2.1.1] — 2026-12-25
- Validación física de sesión HTTPS persistente y telemetría autenticada solo lectura en ASKEY RTF8225VW (`74/74` pruebas).
