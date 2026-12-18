# Política de Privacidad / Privacy Policy — AppFolder Launcher

**Versión / Version:** 1.1  
**Última actualización / Last updated:** 2026-12-18  
**Responsable / Publisher:** AppFolder  
**Contacto / Contact:** appfolder.team@outlook.com

---

## Español

### 1. Resumen
AppFolder Launcher es una aplicación de escritorio para Windows 10 y Windows 11. **No incluye SDKs de telemetría automática, analítica de comportamiento, publicidad ni envío automático de reportes de fallos.** La mayor parte de tus datos se guarda únicamente en tu dispositivo. Algunas funciones opcionales o voluntarias realizan conexiones HTTPS externas detalladas en la sección 3.

### 2. Información almacenada localmente
En instalaciones de Microsoft Store (MSIX), Windows virtualiza automáticamente `%AppData%` y `%LocalAppData%` dentro de `%LocalAppData%\Packages\<PackageFamilyName>\LocalCache\`, aislados por usuario de Windows.

- **Configuración general** (`%AppData%\AppFolderLauncher\settings.json`, más copias `.bak` y archivos dañados `.corrupt`): preferencias visuales, idioma, temas, atajos, configuración de barras y widgets, contadores locales de uso, notas rápidas, hasta 15 textos fijados del portapapeles inteligente y registro de aceptación legal (estado, fecha UTC y versión).
- **Distribución del escritorio** (`%AppData%\AppFolderLauncher\layout.json`, más `.bak` y `.corrupt`): nombres y posiciones de carpetas, nombres visibles y rutas locales de aplicaciones, archivos o carpetas vinculadas, categorías y contador local de aperturas por acceso directo.
- **Notas sincronizadas opcionales** (`AppFolder_Notes.json`): solo si configuras una carpeta externa de sincronización, se guarda una copia en texto plano en esa ubicación.
- **Respaldos y perfiles** (`backups\` y `profiles\`): hasta 20 respaldos JSON automáticos y hasta 50 perfiles de escritorio (Workspaces) guardados manualmente.
- **Registros locales de diagnóstico** (`launcher.log` y `startup_trace.log`): detalles técnicos de errores no controlados y trazas de arranque. Nunca se envían automáticamente; se rotan al alcanzar 2 MB conservando como máximo un archivo anterior (`.1`).
- **Caché de iconos** (`%LocalAppData%\AppFolderLauncher\IconCacheV2\`): imágenes PNG extraídas localmente de tus aplicaciones.
- **Control de frecuencia de soporte** (`%LocalAppData%\AppFolderLauncher\support_rate.txt`): marcas de tiempo locales para aplicar la espera de 30 segundos y el límite de 10 reportes por hora.
- **Caché de licencias sin conexión** (`%LocalAppData%\AppFolderLauncher\entitlement.bin`, solo MSIX): almacena el estado verificado de tus complementos cifrado con Windows DPAPI (`CurrentUser`), vinculado a tu identificador de usuario de Windows (SID), equipo y paquete, con verificación de integridad y vigencia máxima sin conexión de 14 días.
- **Solo en memoria RAM (no se guarda en disco):** hasta 25 elementos recientes no fijados del portapapeles inteligente (texto ≤ 4,000 caracteres o imágenes), caché de clima (30 min), caché de carátulas (hasta 40 elementos), captura temporal para difuminado de carpetas y caché de iconos en memoria (hasta 512 entradas).

> **Portapapeles inteligente:** está desactivado por defecto (requiere Power Widgets) y respeta los marcadores de privacidad de Windows (`ExcludeClipboardContentFromMonitorProcessing` y `CanIncludeInClipboardHistory`) para no capturar contraseñas u otros datos marcados como sensibles por gestores de contraseñas.

> **Aviso de seguridad:** `settings.json`, `layout.json`, `AppFolder_Notes.json`, respaldos y registros se almacenan en texto plano dentro de tu perfil de Windows. Protege tu sesión con contraseña o PIN y evita guardar contraseñas en notas rápidas o textos fijados.

### 3. Comunicaciones externas
Toda conexión externa transmite técnicamente tu dirección IP y encabezados estándar de red al proveedor correspondiente.

| Tipo | Servicio / Destino | Cuándo se activa | Datos enviados |
| :--- | :--- | :--- | :--- |
| Automática (solo MSIX) | Microsoft Store (`StoreContext`) | Al iniciar la app, comprar o restaurar licencias | Estado de sesión gestionado por Windows (no vemos tarjetas ni contraseñas). |
| Opcional | `https://geocoding-api.open-meteo.com/v1/search` | Widget de clima activo con ciudad manual (por defecto «Ciudad de México»; **campo vacío no realiza consultas**) | Nombre de la ciudad. |
| Opcional | `https://ipwho.is/` | Widget de clima activo **solo** si escribes `auto` explícitamente | Dirección IP (para estimar ciudad y coordenadas aproximadas). |
| Opcional | `https://api.open-meteo.com/v1/forecast` | Widget de clima activo con ubicación configurada | Latitud y longitud resueltas. |
| Opcional | `https://itunes.apple.com/search` y `*.mzstatic.com` (HTTPS) | Widget multimedia activo (Power Widgets), carátula habilitada, sesión activa y miniatura de Windows < 260 px | Título y artista de la pista actual. |
| Voluntaria | `https://www.google.com/search` | Al ejecutar una búsqueda web en Buscador Global Pro (`Alt + Space`) | Texto buscado (se abre en tu navegador predeterminado). |
| Voluntaria | Google Apps Script (`script.google.com`) → `appfolder.team@outlook.com` | Al confirmar el diálogo de envío en «Reportar problema» | Tipo, asunto, descripción, correo opcional y (si lo mantienes marcado) diagnóstico técnico con extracto de `launcher.log` redactado automáticamente (oculta rutas de perfil, usuario, equipo, rutas de red, correos, IPv4/IPv6 y SIDs). |
| Voluntaria | `ms-windows-store://` y `mailto:` | Al pulsar botones de canje, actualizaciones o correo | Manejadores nativos de Windows. |

*Nota sobre Google Apps Script:* los registros internos de la infraestructura de Google no están bajo nuestro control; no podemos garantizar si Google conserva metadatos temporales o direcciones IP ni su plazo exacto.

### 4. Conservación y eliminación
- **Actualizaciones MSIX:** los datos dentro del contenedor virtualizado se conservan automáticamente.
- **Desinstalación MSIX:** Windows elimina automáticamente todos los datos del contenedor (incluidos `settings.json`, `layout.json`, respaldos, perfiles, registros y cachés). Los respaldos exportados manualmente y `AppFolder_Notes.json` (si están en una carpeta externa) deben borrarse manualmente.
- **Compilaciones independientes:** cierra la app, desactiva el inicio automático y elimina `%AppData%\AppFolderLauncher` y `%LocalAppData%\AppFolderLauncher`.
- **Reportes de soporte:** se conservan en nuestra bandeja únicamente el tiempo necesario para atender tu solicitud.

### 5. Derechos y contacto
Puedes exportar/importar tus datos en JSON, desactivar cualquier widget, mantener una ciudad manual o vacía, desactivar el portapapeles inteligente o eliminar tus archivos locales en cualquier momento. Para ejercer derechos de acceso, rectificación, cancelación u oposición (ARCO o equivalentes) respecto a mensajes enviados a soporte, escribe a **appfolder.team@outlook.com**.

---

## English

### 1. Summary
AppFolder Launcher is a desktop application for Windows 10 and Windows 11. **It does not include automatic telemetry SDKs, behavioral analytics, ad tracking, or automatic crash reporting.** Most of your data remains solely on your device. Certain optional or voluntary features make the external HTTPS requests listed in Section 3.

### 2. Information Stored Locally
On Microsoft Store (MSIX) installations, Windows automatically virtualizes `%AppData%` and `%LocalAppData%` inside `%LocalAppData%\Packages\<PackageFamilyName>\LocalCache\`, isolated per Windows user.

- **General settings** (`%AppData%\AppFolderLauncher\settings.json`, plus `.bak` recovery copies and `.corrupt` quarantined files): visual preferences, language, themes, hotkeys, bar and widget configurations, local usage counters, sticky notes, up to 15 pinned smart-clipboard text entries, and your legal acceptance record (status, UTC timestamp, and version).
- **Desktop layout** (`%AppData%\AppFolderLauncher\layout.json`, plus `.bak` and `.corrupt`): folder names and positions, display names and local paths of pinned apps, files, or folders, categories, and local per-shortcut launch counts.
- **Optional synced notes** (`AppFolder_Notes.json`): only if you configure an external sync folder, a plain-text copy of your sticky notes is saved there.
- **Backups and profiles** (`backups\` and `profiles\`): up to 20 automatic JSON backup bundles and up to 50 manually saved Workspace Profiles.
- **Local diagnostic logs** (`launcher.log` and `startup_trace.log`): technical details for unhandled exceptions and startup traces. Never uploaded automatically; rotated at 2 MB, keeping at most one previous file (`.1`).
- **Icon cache** (`%LocalAppData%\AppFolderLauncher\IconCacheV2\`): PNG icons extracted locally from your applications.
- **Support rate-limit log** (`%LocalAppData%\AppFolderLauncher\support_rate.txt`): local timestamps used to enforce the 30-second cooldown and 10-report/hour limit on voluntary submissions.
- **Offline license cache** (`%LocalAppData%\AppFolderLauncher\entitlement.bin`, MSIX only): stores verified add-on status encrypted via Windows DPAPI (`CurrentUser`), tied to your Windows user identifier (SID), device, and package, with integrity verification and a 14-day offline validity window.
- **RAM-only data (never written to disk):** up to 25 recent unpinned smart-clipboard entries (text ≤ 4,000 characters or images), weather cache (30 min), album art cache (up to 40 items), temporary folder-blur screen capture, and in-memory icon cache (up to 512 entries).

> **Smart Clipboard:** disabled by default (requires Power Widgets) and respects Windows privacy markers (`ExcludeClipboardContentFromMonitorProcessing` and `CanIncludeInClipboardHistory`) so passwords or sensitive items copied from password managers are not captured.

> **Security notice:** `settings.json`, `layout.json`, `AppFolder_Notes.json`, backups, and logs are stored in plain text inside your Windows profile. Protect your Windows account with a password or PIN and avoid storing passwords in sticky notes or pinned clipboard entries.

### 3. External Communications
Any request to an external server technically exposes your IP address and standard network headers to that provider.

| Type | Service / Endpoint | When triggered | Data sent |
| :--- | :--- | :--- | :--- |
| Automatic (MSIX only) | Microsoft Store (`StoreContext`) | On startup, purchase, or license restore | Session state managed by Windows (we never see cards or passwords). |
| Optional | `https://geocoding-api.open-meteo.com/v1/search` | Weather widget enabled with a manual city (default "Ciudad de México"; **blank field makes no requests**) | City name. |
| Optional | `https://ipwho.is/` | Weather widget enabled and **explicitly** set to `auto` | IP address (to estimate approximate city and coordinates). |
| Optional | `https://api.open-meteo.com/v1/forecast` | Weather widget enabled with a configured location | Resolved latitude and longitude. |
| Optional | `https://itunes.apple.com/search` and `*.mzstatic.com` (HTTPS) | Media widget enabled (Power Widgets), album art on, active session, Windows thumbnail < 260 px | Current track title and artist. |
| Voluntary | `https://www.google.com/search` | Triggering a web search in Global Search Pro (`Alt + Space`) | Search query (opens in your default browser). |
| Voluntary | Google Apps Script (`script.google.com`) → `appfolder.team@outlook.com` | After confirming the prompt in "Report Issue" | Category, subject, description, optional reply email, and (if checked) technical diagnostics with an automatically redacted `launcher.log` excerpt (masks profile paths, username, machine name, network paths, emails, IPv4/IPv6, and Windows SIDs). |
| Voluntary | `ms-windows-store://` and `mailto:` | Clicking redeem, updates, or email buttons | Native Windows handlers. |

*Note on Google Apps Script:* internal Google infrastructure logs are outside our control; we cannot guarantee whether Google retains temporary metadata or IP addresses, or their exact retention period.

### 4. Retention and Deletion
- **MSIX updates:** data inside the virtualized container is preserved automatically.
- **MSIX uninstallation:** Windows automatically removes all data inside the container (`settings.json`, `layout.json`, backups, profiles, logs, and caches). Manually exported backups and `AppFolder_Notes.json` (if in an external folder) must be deleted manually.
- **Unpackaged builds:** close the app, disable startup, and manually delete `%AppData%\AppFolderLauncher` and `%LocalAppData%\AppFolderLauncher`.
- **Support reports:** retained in our inbox only as long as needed to handle your request.

### 5. Rights and Contact
You can export/import your data as JSON, disable any widget, keep a manual or blank city, keep Smart Clipboard off, or delete local files at any time. To request access, correction, or deletion of voluntary support emails, contact **appfolder.team@outlook.com**.
