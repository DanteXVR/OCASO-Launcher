# OCASO Launcher

**[Descargar OCASO.exe para Windows x64](https://github.com/DanteXVR/OCASO-Launcher/releases/latest/download/OCASO.exe)** · [Novedades y versiones](https://github.com/DanteXVR/OCASO-Launcher/releases) · [Colección de Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3861105616)

Instala el perfil de OCASO para Project Zomboid B42.23. Necesitas Windows de 64 bits, .NET Framework 4.8 y el juego instalado desde Steam.

## Primera instalación

1. Descarga y abre **OCASO.exe**. Acepta la instalación para tu usuario. En adelante, usa el acceso directo del escritorio.
2. Cierra Project Zomboid. Si usabas una copia local de Viewpoint Nightly, retírala antes de usar la edición de Workshop.
3. En **Instalación**, abre la colección y elige **Suscribirse a todos**. Si ya estás suscrito, pasa al siguiente paso.
4. Revisa las carpetas, las teclas y la memoria en **Ajustes**. Comprueba la casilla de ZombieBuddy si Steam ya usa `-agentlib:zbNative`.
5. Pulsa **Instalar perfil**. El launcher comprueba los mods de Workshop y crea una copia antes de aplicar los cambios.
6. En **Inicio**, pulsa **Jugar**. Revisa los permisos de los mods Java. Reinicia el juego después de autorizar Chad Optimizer. Si cambia el límite de memoria, vuelve a aplicar tus ajustes con **Reparar**.

## Actualizaciones

Al abrirse, la aplicación consulta el canal de GitHub. Si hay una versión nueva, comprueba su firma de OCASO y la integridad de la descarga. Cuando la pantalla Versiones lo indique, cierra y vuelve a abrir el launcher. Puedes seguir usando la versión instalada sin conexión. Para actualizar el perfil del juego usa **Reparar** con Project Zomboid cerrado.

Solo necesitas el ejecutable. El archivo `canal.txt` es para la aplicación. Windows puede mostrar una advertencia porque el ejecutable no tiene firma Authenticode. Descárgalo únicamente desde este repositorio. GitHub genera archivos ZIP y TAR del repositorio de documentación que no contienen el programa.

## Respaldos

**Desinstalar perfil y restaurar** recupera los archivos gestionados por el instalador y conserva las suscripciones de Steam, partidas, cachés y permisos de Java. Los cambios posteriores sobre esos archivos se reemplazan al restaurar. Se guarda otra copia antes de hacerlo. Usa **Abrir respaldos** para localizarlas. Conserva la carpeta `%LOCALAPPDATA%\OCASO\060`.

Para retirar también el launcher, ciérralo, elimina el acceso directo y retira los ejecutables y archivos del canal en `%LOCALAPPDATA%\OCASO` conservando los respaldos.
