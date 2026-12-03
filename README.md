# Skop0 — Escáner de Seguridad, Vulnerabilidades y Topología de Red (by NoneIT)

Aplicación de escritorio para Windows diseñada para **descubrir dispositivos en tu red local, construir mapas de topología interactivos, auditar riesgos prácticos de seguridad y detectar vulnerabilidades CVE** de forma rápida, limpia y no destructiva.

![Version](https://img.shields.io/badge/Skop0-v1.4.0-22d3ee)
![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0ea5e9)
![NVD](https://img.shields.io/badge/CVE-NVD%20API%20v2-10b981)

---

## Descarga Oficial (Instalador Windows)

- **Última versión (`v1.4.0`):** [**Descargar `Skop0_Setup_v1.4.0.exe` (51.4 MB)**](https://github.com/MartinQuintana2077/skop0-app/releases/latest)

### Requisitos
- **Sistema operativo:** Windows 10 / Windows 11 (64-bit).
- **Motor Nmap:** incluido de forma opcional durante el asistente de instalación si aún no lo tienes en tu equipo.
- **Cuenta activa:** inicio de sesión con Google y licencia activada por el administrador de **NoneIT**.

---

## Capturas de Pantalla

![Panel Principal — Skop0 v1.4.0](docs/screenshots/00_home.png)

| Acceso Seguro (Login) | Topología Interactiva L2/L3 |
|:---:|:---:|
| ![Login](docs/screenshots/00_login.png) | ![Topología](docs/screenshots/05_topology.png) |

| Historial de Auditorías | Detalles y Lista de Dispositivos |
|:---:|:---:|
| ![Historial](docs/screenshots/01_dashboard.png) | ![Dispositivos](docs/screenshots/02_devices.png) |

| Consola de Auditoría en Tiempo Real | Vulnerabilidades CVE & Telemetría |
|:---:|:---:|
| ![Consola](docs/screenshots/03_console.png) | ![Vulnerabilidades](docs/screenshots/04_vulnerabilities.png) |

---

## Qué incluye Skop0 `v1.4.0`

- **Auditoría de Seguridad Práctica + Índice de Salud (`0–100`)** — Chequeos defensivos no destructivos de servicios expuestos de riesgo (Telnet, FTP, VNC, RDP, bases de datos abiertas, HTTP sin HTTPS), vigencia de certificados SSL/TLS (`443/8443`) y flujos RTSP sin autenticación (`554/8554`), con puntaje de salud (`A–F`) y guías paso a paso de remediación en español.
- **Panel Lateral de Herramientas en Vivo** — Monitor gráfico de latencia Ping RTT en tiempo real (promedio, jitter y pérdida), acceso directo a panel web, re-escaneo individual de equipo, chequeo TLS/RTSP bajo demanda y Wake-on-LAN con confirmación explícita.
- **Comparador de Auditorías (`Diff`)** — Compara dos auditorías por dirección MAC para identificar al instante equipos nuevos, desconectados, cambios de puertos/CVEs/IP y evolución de la salud de tu red.
- **Informes Ejecutivos PDF y Exportación CSV** — Genera reportes imprimibles/PDF con plan de acción priorizado y descarga el inventario completo en formato CSV UTF-8 listo para Excel.
- **Detección Automática de Nombres Reales** — Identifica automáticamente equipos mediante ARP/Nmap, mDNS/SSDP/UPnP multi-interfaz, Google Cast, Roku, Samsung Smart TV, títulos HTTP y certificados TLS, sin configuración manual.
- **Escaneo Ultrarrápido & Puente de Subred** — Motor en 2 etapas con cruce automático contra la base oficial NVD (CVSS v3.1) y soporte para auditar subredes externas sin perder tu conexión a Internet.
- **Topología Interactiva & Planos de Planta** — Vista Árbol, Burbujas y ubicación de nodos sobre el plano de tu oficina o planta, con 5 paletas de color, respaldos portátiles `.skop0` y actualizaciones automáticas integradas.

---

## Uso Autorizado y Cumplimiento

Skop0 es una herramienta de diagnóstico, inventario y auditoría defensiva de redes diseñada **exclusivamente para redes propias o entornos donde el operador cuenta con autorización expresa del propietario o administrador**.

- Todas las comprobaciones de seguridad son **no destructivas**.
- Las acciones administrativas locales como **Wake-on-LAN** exigen confirmación explícita antes de enviarse y operan únicamente dentro de la LAN local.
- El usuario es responsable de operar la herramienta respetando las políticas de su organización y la normativa aplicable (en Chile: **Ley N° 21.459** sobre Delitos Informáticos, **Ley N° 21.663** Marco de Ciberseguridad y **Ley N° 19.628 / Ley N° 21.719** de Protección de Datos Personales, junto con buenas prácticas **ISO/IEC 27001**).

---

## Contacto y Autor

**Martín Quintana** — **NoneIT** · Ciberseguridad de Redes & Desarrollo Full-Stack
