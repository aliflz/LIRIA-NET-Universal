# SECURITY.md — Política y Arquitectura de Seguridad (LIRIA NET Universal V1.0.0-beta.2.2)

## 1. Modelo de Autorización en 4 Capas Independientes
LIRIA NET Universal implementa una única fuente de verdad en el backend (`AdminAuthorityController`) y nunca confía en el estado visual de QML como mecanismo de seguridad:
1. **Modo Protegido (predeterminado al arranque):** bloquea cualquier escritura.
2. **Modo Administrador de LIRIA NET:** sesión temporal explícita con autorizaciones de un solo uso vinculadas a `(operation_id, plan_fingerprint_sha256)`.
3. **Elevación Windows (UAC):** verificada mediante `IsUserAnAdmin()`, nunca permanente y restringida a operaciones en lista blanca (`windows.dns.set_ipv4`, `windows.dns.restore_ipv4`, `windows.dns.set_dhcp`) sin shell ni PowerShell arbitrario.
4. **Sesión del Router:** aislada por host con `TlsPinningStore` (huella SHA-256 por router), `LocalTargetGuard` (anti-SSRF/anti-redirecciones externas), `defusedxml` (anti-XXE/Billion Laughs) y circuit breaker.

## 2. Operaciones Permanentemente Bloqueadas (Nivel C)
LIRIA NET nunca modifica automáticamente:
- WAN del operador, VLAN, GPON, VoIP, IPTV, ACS/TR-069, Firewall global, Administración remota, Credenciales administrativas, Firmware ni Factory Reset.
- SSID ni contraseña Wi-Fi al cambiar de perfil.
- Firewall de Windows, Windows Defender, IPv6, Winsock, adaptadores VPN o claves genéricas del Registro.

## 3. Estado de Firma Digital Authenticode
- Los binarios de `1.0.0-beta.2.2` actualmente generados son **candidatos sin firma digital Authenticode** mientras se decide la adquisición de un certificado de confianza pública.
- Los manifiestos `SHA256SUMS.txt` verifican la **integridad del archivo descargado**, pero no sustituyen una firma Authenticode ni eliminan avisos de reputación de Windows SmartScreen.
- Nunca recomendamos desactivar Windows Defender ni SmartScreen para instalar el software.

## 4. Reporte Responsable de Vulnerabilidades
Si detecta un fallo de seguridad, abra un aviso sin incluir contraseñas, cookies, `SessionID`, direcciones IP WAN públicas, MAC ni capturas de red privada.
