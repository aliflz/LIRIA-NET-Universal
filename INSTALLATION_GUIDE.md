# Guía de Instalación y Recuperación — LIRIA NET Universal V1.0.0-beta.2.2
## Champagne Signature Edition (Windows x64)

## Requisitos del Sistema
- **Sistema Operativo:** Windows 10 o Windows 11 (64 bits, x64).
- **Permisos:** Usuario estándar (no requiere privilegios administrativos para instalar en `%LOCALAPPDATA%\Programs\LiriaNetUniversal` ni para diagnósticos locales). Solo solicita elevación **Windows UAC bajo demanda** cuando el usuario confirma expresamente aplicar o restaurar DNS IPv4 de Windows desde Modo Administrador.
- **Sin dependencias externas:** no requiere Python, PowerShell, terminal ni instalación manual de fuentes (`Manrope` viene empaquetada bajo SIL OFL 1.1).

## Opciones de Instalación (`1.0.0-beta.2.2`)

### Opción 1 — Instalador Windows x64 (`LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Setup_x64.exe`)
1. Verifique la integridad del archivo descargado comparando su `SHA-256` con `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Setup_x64.exe -Algorithm SHA256
   ```
2. Ejecute el instalador. **Aviso transparente:** esta versión pre-release aún es un **candidato sin firma digital Authenticode** (pendiente de certificado de confianza pública), por lo que Windows SmartScreen puede mostrar aviso de *"Editor desconocido"*. Nunca recomendamos desactivar Windows Defender ni SmartScreen.
3. El instalador instala en `%LOCALAPPDATA%\Programs\LiriaNetUniversal` sin instalar drivers, sin alterar firewall y sin modificar la configuración de red.

### Opción 2 — Paquete Portable ZIP (`LIRIA_NET_UNIVERSAL_V1_0_BETA_2_2_Portable_x64.zip`)
1. Extraiga el archivo ZIP en una carpeta local con permisos de escritura.
2. Ejecute `LiriaNetUniversal.exe`.

## Actualización desde Beta 2.1 / Beta 2 / Beta 1.1 y Coexistencia
- Conserva automáticamente tu tema guardado, preferencias, historial SQLite y puntos de restauración de **LIRIA Recovery Center** en `%LOCALAPPDATA%\LiriaNetUniversal`.
- Instalaciones nuevas arrancan con el tema insignia **Champagne Signature** y siempre en **Modo Protegido**.
- Coexiste de forma 100 % independiente con **LIRIA NET Personal**.

## Desinstalación Limpia y Recuperación
- Desde *Configuración de Windows → Aplicaciones instaladas → LIRIA NET Universal → Desinstalar*.
- Por defecto conserva `%LOCALAPPDATA%\LiriaNetUniversal` para proteger tus copias de **LIRIA Recovery Center** (con opción de eliminación voluntaria).
