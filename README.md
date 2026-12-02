# MaSync

Sincronización de carpetas para el ordenador y el móvil: del equipo, la red y la nube (OneDrive, Google Drive, Dropbox…); antes de tocar nada enseña el plan completo, y lo programado se lanza solo aunque la app esté cerrada.

**Aplicación gratuita para Windows y Android desarrollada por [Masoft.es](https://masoft.es)**

- **Windows 1.4.7:** [instalador](https://github.com/MaSoft/MaSync/releases/download/escritorio-v1.4.7/MaSync_Setup_v1.4.7.exe)
- **Android (MASyncMov) 1.3.3:** [APK](https://github.com/MaSoft/MaSync/releases/download/android-v1.3.3/MASyncMov-1.3.3.apk)

Más información y los manuales también en [masoft.es](https://masoft.es/descargas.html#masync).

![MaSync en el ordenador y en el móvil](capturas/01-portada-portada.webp)

Primero analiza y enseña qué va a copiar, borrar o renombrar; solo se aplica lo que confirmas. PC y móvil se enlazan con un código QR, cifrado, por la red de casa o por Tailscale; sin cuentas ni servidores de Masoft.

## Windows 1.4.7

**Windows 10 / 11 · 64 bits** · [Página de la versión](https://github.com/MaSoft/MaSync/releases/tag/escritorio-v1.4.7)

- **Instalador:** [`MaSync_Setup_v1.4.7.exe`](https://github.com/MaSoft/MaSync/releases/download/escritorio-v1.4.7/MaSync_Setup_v1.4.7.exe) · 60,3 MB · SHA-256 `83ab266fcd5b9d8bb247c22704a4a1f85606faa6a31d8b688c2fc98782c8d3af`

### Qué hace
- Trabajos reutilizables: dos carpetas, el modo y qué hacer si un archivo cambió en los dos lados, se definen una vez.
- Cinco modos: bidireccional, copiar o mover, en espejo o acumulando.
- Carpetas del equipo, de la red y de la nube (OneDrive, Google Drive, Dropbox…) directamente, sin montar unidades.
- Primero el plan: cada archivo con su tamaño, fecha y lo que se hará con él; se puede filtrar y decidir uno a uno.
- Renombrados: lo que solo cambió de nombre se renombra en el otro lado en vez de copiarse entero.
- Automático al cambiar algo, cada cierto tiempo, a una hora o en una fecha, con un servicio de Windows que funciona con la app cerrada.
- Protecciones: parar si cambia más del % que eliges y guardar lo borrado unos días antes de eliminarlo del todo.
- Avisos al móvil por NTFY, historial de cada sincronización y panel web para lanzar Trabajos desde el móvil.
- Enlace con MASyncMov, la app de Android: el móvil sincroniza sus carpetas con las del PC.

### Requisitos

| | |
|---|---|
| Sistema | Windows 10 u 11 de 64 bits |
| Instalación | Instalador: pide permisos de administrador porque instala el servicio de Windows que lanza lo programado. Lleva todo dentro (no hace falta Python ni WinFsp). |
| Espacio | Unos 250 MB |
| Móvil | Opcional: MASyncMov en Android 13 o superior, en la misma red o por Tailscale. |

### Capturas

| | |
|---|---|
| ![Plan](capturas/02-pc-pc_principal.webp)<br>**Plan.** Lo que va a pasar con cada archivo antes de sincronizar, y el resultado. | ![Trabajos](capturas/03-pc-pc_error.webp)<br>**Trabajos.** Cada Trabajo con su estado, la última vez y la próxima. |
| ![Editor](capturas/04-pc-pc_editor.webp)<br>**Editor.** Las dos carpetas (del equipo, de la red o de la nube) y el modo. | ![Automatizar](capturas/05-pc-pc_automatizar.webp)<br>**Automatizar.** Cuándo se lanza solo y sus protecciones. |
| ![Configuración](capturas/06-pc-pc_configuracion.webp)<br>**Configuración.** Servicio de Windows, avisos al móvil y panel web. |  |

## Android (MASyncMov) 1.3.3

**Android 13 o superior · 64 bits** · [Página de la versión](https://github.com/MaSoft/MaSync/releases/tag/android-v1.3.3)

- **APK:** [`MASyncMov-1.3.3.apk`](https://github.com/MaSoft/MaSync/releases/download/android-v1.3.3/MASyncMov-1.3.3.apk) · 72,9 MB · SHA-256 `aa894e9ce95b732d6e6fcb8ac3e73edd96f2b6afdd78151240db886c677f144a`

### Qué hace
- Móvil, PC y nube: la otra carpeta puede ser del propio móvil (o la tarjeta), de un PC con MaSync o de una nube.
- Primero el plan: Analizar enseña cada archivo y lo que se hará con él.
- Cinco modos: bidireccional, copiar o mover, en espejo o acumulando.
- Decidir varias filas a la vez: gana el más reciente, el de mayor tamaño, copiar, eliminar o nada.
- Renombrados: el mismo contenido con otro nombre se renombra, no se copia entero.
- Enlace cifrado con el PC: código QR de un solo uso y clave en el almacén seguro del móvil.
- Automático cada X minutos o cada día; solo con Wi-Fi o cargando, si quieres.
- Protecciones: límite de cambios (el % que eliges) y cuarentena de lo borrado.
- Historial de cada sincronización con lo copiado, lo borrado y los errores.

### Requisitos

| | |
|---|---|
| Sistema | Android 13 o superior, procesador de 64 bits (ARM64). |
| Espacio | Unos 160 MB una vez instalada. |
| Con el PC | MaSync 1.3.0 o superior con «Móvil › Permitir el enlace» encendido; misma red o Tailscale en los dos. |
| Permisos | Acceso a todos los archivos (obligatorio); avisos y batería sin restricciones (recomendados). |
| Instalación | Se descarga el APK en el móvil y se abre; Android pide permiso para instalar aplicaciones de esa fuente. |

### Capturas

| | |
|---|---|
| ![Plan](capturas/07-movil-plan.webp)<br>**Plan.** Qué se copia, borra o renombra, y qué hacer con un archivo. | ![Decidir](capturas/08-movil-decidir.webp)<br>**Decidir.** Varias filas a la vez y la confirmación antes de sincronizar. |
| ![Trabajo y conexiones](capturas/09-movil-editor.webp)<br>**Trabajo y conexiones.** Carpeta del móvil con un PC o una nube, y las conexiones. | ![Historial](capturas/10-movil-historial.webp)<br>**Historial.** Cada sincronización y, si algo falla, qué ha pasado. |

## Instalación y comprobación

- **Windows:** el instalador no está firmado digitalmente: Windows puede mostrar «Windows protegió su PC». Pulsa «Más información» y «Ejecutar de todas formas».
- **Android:** la aplicación no está en Google Play. Se descarga el APK en el móvil y se abre; Android pide permiso para instalar aplicaciones de esa fuente y Google Play Protect puede avisar de que no conoce la aplicación.

Para comprobar una descarga, en PowerShell `Get-FileHash .\<archivo>` debe dar la huella SHA-256 de arriba.

## Aviso legal

MaSync es gratuito y se entrega tal cual, sin garantía de ningún tipo. Al descargarlo y usarlo aceptas el aviso legal y las limitaciones de su manual.

> ⚠ Sincronización con eliminaciones reales Revisa siempre el plan antes de sincronizar: lo borrado a mano no se recupera desde MaSync.
> ⚠ Sincronización con eliminaciones reales Según el modo, MASyncMov borra archivos de verdad en el móvil, en el PC o en la nube. Revisa siempre el plan antes de pulsar Sincronizar. Con la cuarentena activa, lo borrado se puede recuperar mientras se guarde.

**Limitaciones y exclusión de responsabilidad**
- Esta aplicación se proporciona tal cual , sin garantía de ningún tipo.
- El autor no se hace responsable de pérdidas de datos derivadas de su uso, incluidas las eliminaciones confirmadas por el usuario.
- Las protecciones reducen pero no eliminan el riesgo de un Trabajo mal configurado.
- Las nubes se manejan con rclone (licencia MIT), incluido en la app sin cambios.
- Quien tenga el móvil desbloqueado puede usar sus Trabajos: protégelo con el bloqueo de pantalla.

Este repositorio solo contiene las aplicaciones compiladas y su documentación. © Masoft.es. Todos los derechos reservados.
