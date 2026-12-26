# Guía de Usuario — LIRIA NET Universal V1.0 (Beta 2.1)
## Champagne Signature Edition

Bienvenido a **LIRIA NET Universal**, una aplicación gratuita para Windows diseñada para ayudarte a entender, diagnosticar y cuidar tu conexión a Internet con total claridad y seguridad.

---

## 1. ¿Qué es LIRIA NET Universal?
Es un centro de diagnóstico y conectividad inteligente que funciona con **cualquier router y operador de Internet** usando las herramientas nativas de Windows. No requiere iniciar sesión en tu router ni crear ninguna cuenta.

## 2. Cómo instalarlo o usarlo en modo Portable
- **Instalador (`Setup_x64.exe`):** haz doble clic y sigue el asistente. Se instala en tu carpeta de usuario (`%LOCALAPPDATA%\Programs\LiriaNetUniversal`) sin exigir privilegios de administrador ni modificar configuraciones de tu red.
- **Portable (`Portable_x64.zip`):** descomprime en una carpeta y ejecuta `LiriaNetUniversal.exe`.
- **Desinstalación:** desde *Configuración de Windows → Aplicaciones instaladas → LIRIA NET Universal → Desinstalar*.

> **Nota sobre Windows SmartScreen:** La versión Beta 2.1 todavía es un candidato pre-release **sin firma digital Authenticode**. Windows puede mostrar un aviso de *"Editor desconocido"*. Puedes verificar la integridad del archivo descargado comparando su código `SHA-256` con `SHA256SUMS.txt` (en PowerShell: `Get-FileHash <archivo> -Algorithm SHA256`).

## 3. Cómo usar Inicio y los Perfiles Inteligentes
En **Inicio**, elige cómo usas tu conexión:
- **Equilibrado:** estabilidad general y navegación confiable.
- **Gaming:** prioriza latencia estable, bajo jitter, 0 % de pérdida y detección de bufferbloat.
- **Streaming:** prioriza capacidad sostenida y estabilidad continua.
- **Productividad:** prioriza videollamadas estables, DNS confiable y compatibilidad con VPN.

Pulsa **«Analizar y Optimizar»**. Si tu conexión ya funciona en condiciones óptimas, LIRIA NET te dirá con honestidad: *«Tu conexión ya está optimizada. No se necesitan cambios»*.

## 4. ¿Qué significa Modo Protegido vs Modo Administrador?
- **Modo Protegido (siempre activo al iniciar):** analiza toda tu red, mide velocidad, revisa DNS/MTU/NAT/Wi-Fi y genera recomendaciones **sin cambiar absolutamente nada** en tu equipo ni en tu router.
- **Modo Administrador:** se activa desde la sección **Administrador** o desde el interruptor ubicado encima de tu perfil en la barra lateral. Te permite gestionar planes de optimización firmados, reglas de automatización y respaldos en **LIRIA Recovery Center**.

## 5. Qué puede modificar y qué NO modifica nunca
- **En Beta 2.1:** los planes DNS firmados operan en **simulación verificada** con respaldo transaccional hasta completar la validación de escritura UAC en Windows limpio; las escrituras sobre routers permanecen bloqueadas por seguridad.
- **Nunca se modifica automáticamente:** configuración WAN del operador, VLAN, GPON, VoIP, IPTV, firewall global, firmware, restablecimiento de fábrica, ni tu nombre o contraseña Wi-Fi.
- **Honestidad técnica:** LIRIA NET no promete aumentar los Mbps contratados, eliminar CG-NAT del operador ni garantizar menor ping en servidores externos de juegos.

## 6. Respaldos y Restauración (*LIRIA Recovery Center*)
Antes de cualquier operación compatible, LIRIA NET guarda tu configuración exacta en disco (SQLite + archivo JSON atómico). Puedes ver y restaurar tus copias en cualquier momento desde **Administrador → Respaldo** o **Avanzado → Optimización**.

## 7. ¿Por qué algunos routers muestran menos datos?
Cada fabricante y operador expone capacidades diferentes. Si tu router no anuncia UPnP ni dispone de adaptador verificado, LIRIA NET sigue funcionando al 100 % en **Modo Local Windows** y te ofrece abrir el panel oficial de tu router en tu navegador cuando lo necesites.

## 8. Cómo reportar un error sin compartir datos privados
Usa **Ajustes → Privacidad → Exportar diagnóstico sanitizado**. El archivo generado elimina automáticamente contraseñas, tokens y datos privados antes de que puedas compartirlo.
