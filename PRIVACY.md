# PRIVACY.md — Política de Privacidad (LIRIA NET Universal V1.0.0-beta.2.2)

## 1. Compromisos de Privacidad
- **Local-First:** todo diagnóstico, historial de velocidad y punto de recuperación se guarda exclusivamente en su equipo (`%LOCALAPPDATA%\LiriaNetUniversal`).
- **Cero telemetría de uso:** LIRIA NET Universal no recopila estadísticas de uso, identificadores de usuario, publicidad ni seguimiento en segundo plano.
- **Sin cuentas obligatorias:** la aplicación funciona íntegramente sin registro ni inicio de sesión en servicios externos.

## 2. Manejo de Credenciales y Secretos
- Por defecto, las credenciales opcionales del router viven únicamente en memoria RAM durante la sesión activa.
- Solo si el usuario activa explícitamente *"Recordar credenciales"* se almacenan en el **Administrador de Credenciales de Windows** mediante el backend nativo Win32 (`advapi32.dll`) bajo el espacio aislado `LiriaNetUniversal.RouterAuth`.
- Ninguna contraseña, cookie ni `SessionID` se escribe jamás en `config.json`, `liria_universal.db`, logs, consola ni exportaciones sanitizadas (`SecretRedactor`).

## 3. Conexiones Externas Realizadas Bajo Demanda
LIRIA NET Universal realiza conexiones a Internet únicamente cuando el usuario ejecuta una herramienta de diagnóstico o medición:
- **Analizar conectividad:** sondas ICMP/TCP/DNS/TLS/HTTP hacia destinos públicos de referencia (`1.1.1.1`, `8.8.8.8`, `9.9.9.9`, `www.cloudflare.com`) para medir latencia real y resolución DNS.
- **Speed Test:** transferencia controlada hacia el proveedor seleccionado por el usuario (Multi-Servidor o Cloudflare).
- **Controles del usuario:** en *Ajustes → Privacidad* puede consultar la vista previa de exportación sanitizada, exportar informes redactados, borrar caché, borrar historial (protegiendo puntos activos de Recovery Center) u olvidar credenciales del router en un clic.
