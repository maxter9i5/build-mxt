# MXT v0.4.0

Build limpio para Windows x64 del cliente **MXT** con su launcher gráfico e integración lista para **mxtMP (Roleplay)**, actualizado al núcleo **v0.9.0**.

## Descarga rápida

Descarga el paquete comprimido desde la sección de [Releases](https://github.com/maxter9i5/build-mxt/releases/latest) (`mxt-win64.zip`) o usa el instalador `MXT-Setup.exe`.

## Novedades v0.4.0

- **Base actualizada a v0.9.0** en launcher, núcleo (`mxt.exe`) y shaders.
- **Plataforma mxtMP independiente**: cliente (`mxtmp.dll`), host (`mxtmp_host.dll`) y servidor (`mxtmp-server.exe`) propios, con lista maestra, eventos y comandos `mxtmp`, sin dependencias externas.
- **Portal Rolear / mxtMP** a pantalla completa: servidores, favoritos, historial, explorar, detalle, guía, perfil con avatar, conexión directa y pantalla de carga con vídeo/música.
- **Benchmark / VIrage** integrado en Sistema.
- **DLSS 5 NR** (passes, style, strength, detail, local tone, skin detail, auto mask, preset).
- **Frame Pacing**, **Texture Sharpness**, **16x Anisotropic Filtering**, **Full-detail Reflections**, **Colour Filter**, **Remove Letterboxing**, **Aspect Ratio + 24 resoluciones** y **`panel_key`**.
- **Ajustes → Lanzador → Carpetas**: si la carpeta del juego no es válida, el launcher abre esa sección con un aviso y el foco en el campo.
- **Cierre automático** del launcher al salir del juego.
- **Estado de conexión real en la pantalla de carga**: `mxtmp.dll` escribe el avance de la unión en `join-status.json` y el launcher lo muestra (lista, huella, conexión, descarga de recursos, conectado). Si el servidor está apagado, usa otra versión de mxtMP o falla la lista, la pantalla de carga muestra el error al momento con **REINTENTAR**, **ELEGIR OTRO SERVIDOR** y **VER CONSOLA** en vez de quedarse en «Sincronizando…».
- **Cancelar la conexión de verdad**: pulsar **OMITIR** (o cerrar la conexión) en la pantalla de carga escribe `cancel-join.txt` y borra las solicitudes pendientes; `mxtmp.dll` aborta el join en curso sin reintentos, cierra el navegador si lo abrió y deja el juego en su menú, devolviendo el control a MXT Launcher. También se aplica al cancelar el diálogo de conexión con el juego precargado.
- **Comprobación de versión de mxtMP**: el launcher lee el protocolo que soporta el `mxtmp.dll` instalado y lo compara con cada servidor de la lista. Si no coincide, muestra «Este servidor necesita otra versión de mxtMP», desactiva **CONECTAR** y ofrece **ACTUALIZAR MXT**; la pantalla de carga muestra el mismo aviso con la versión del servidor y del cliente y un botón para actualizar.
- **Overlay F9/F10 con identidad MXT**: logo MXT y versión MXT 0.4.0; panel F9 de rendimiento por defecto a la derecha, un poco debajo del HUD de armas.
- **Pantalla de carga MXT sin fondo**: la tarjeta de carga (estrellas + logo MXT) flota sobre una ventana transparente, sin fondo negro detrás.
- **Ventana del juego con identidad MXT**: el título de la ventana dice `MXT` (FPS/ms), y la ventana, Alt+Tab y la barra de tareas muestran el icono de MXT (también el icono del ejecutable `mxt.exe`).
- **Botón HISTORIA** (esquina inferior derecha del portal Rolear) para jugar el **modo historia** sin el mod mxtMP.
- **Apoyar a MXT** (PayPal) y enlaces a Discord / build-mxt; actualizador apuntando a `maxter9i5/build-mxt`.

## Qué incluye

- **`mxt-launcher.exe`**: launcher MXT v0.4.0.
- **`mxt.exe`**: núcleo v0.9.0.
- **`mxtmp/`**: cliente y mods de **mxtMP** (`mods/mxtmp_host.dll`, `mods/mxtmp/mxtmp.dll`) y lista maestra (`list-url.txt`).
- **`shader-replace/`**: shaders de la versión v0.9.0.
- **`LICENSE` / `licenses/`**: información de licencias y créditos.

## Instalación y uso

1. Descarga **`mxt-win64.zip`** (o **`MXT-Setup.exe`**) desde [Releases](https://github.com/maxter9i5/build-mxt/releases/latest).
2. Si usas el ZIP, extrae todo el contenido en una carpeta vacía (junto a `SDL3.dll` y las carpetas de runtimes de tu instalación MXT si quieres el paquete completo).
3. Ejecuta **`mxt-launcher.exe`** y completa la configuración inicial indicando la carpeta del juego.
4. Entra al portal **Rolear** para elegir servidor mxtMP y pulsa **CONECTAR** *(dentro del juego, pulsa **F8** para abrir el navegador de servidores)*.

## Licencia

Distribuido bajo licencia **GNU General Public License v3.0 (GPL-3.0-or-later)**. Consulta el archivo [LICENSE](LICENSE).
