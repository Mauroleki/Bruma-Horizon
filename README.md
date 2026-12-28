# Bruma 0.4.0 for Horizon

**[Download / Descargar bruma.hmod](https://github.com/Mauroleki/Bruma-Horizon/raw/refs/heads/main/bruma.hmod)** · [Installation (English)](#installation-english) · [Instalación (Español)](#instalación-español)

**English** · Press **F8** to browse Horizon mods, shaders, resource packs and data packs. Bruma is an independent Rust project inspired by [Resourcify](https://github.com/DeDiamondPro/Resourcify). The interface follows your game language.

**Español** · Pulsa **F8** para explorar mods de Horizon, shaders, paquetes de recursos y paquetes de datos. Bruma es un proyecto independiente en Rust inspirado en Resourcify. La interfaz sigue el idioma del juego.

## Screenshots / Capturas

| English | Español |
| --- | --- |
| [![Bruma 0.4.0 showing shader search, filters and project cards in English](screenshots/0.4.0/catalog-en.png)](screenshots/0.4.0/catalog-en.png) | [![Bruma 0.4.0 con el buscador, filtros y catálogo de shaders en español](screenshots/0.4.0/catalog-es.png)](screenshots/0.4.0/catalog-es.png) |
| [![Vanilla Horizon with English controls and the original project description](screenshots/0.4.0/project-en.png)](screenshots/0.4.0/project-en.png) | [![Ficha de Vanilla Horizon con los controles en español y la descripción original del autor](screenshots/0.4.0/project-es.png)](screenshots/0.4.0/project-es.png) |
| [![Installation review in English with the source and file size](screenshots/0.4.0/confirm-en.png)](screenshots/0.4.0/confirm-en.png) | [![Confirmación de instalación en español con el origen y tamaño del archivo](screenshots/0.4.0/confirm-es.png)](screenshots/0.4.0/confirm-es.png) |

<details>
<summary>More screenshots from 0.3.0 / Más capturas de la versión 0.3.0</summary>

[![Bruma showing the Horizon shader catalog with category filters and installed and active shaders](screenshots/horizon-shaders.png)](screenshots/horizon-shaders.png)

| Browse resource packs on Modrinth | Check a Horizon mod before installing |
| --- | --- |
| [![Modrinth resource packs filtered by game version and category](screenshots/resource-packs.png)](screenshots/resource-packs.png) | [![Zoom mod details, controls, author, and install button](screenshots/mod-details.png)](screenshots/mod-details.png) |
| **Compare shader versions** | **Choose which updates to install** |
| [![ReVespera VXPT shader versions with game compatibility and file sizes](screenshots/shader-versions.png)](screenshots/shader-versions.png) | [![Bruma showing available shader updates and selected projects](screenshots/updates.png)](screenshots/updates.png) |

*Captured in Bruma 0.3.0. Click any screenshot for the full image. Project artwork belongs to the respective creators.*

</details>

## Installation (English)

**Bruma 0.4.0** · Windows x64 · Horizon 26.4.1 nightly `0342a42` · Horizon Launcher 0.2.144 · API 0.2

**Automatic language selection.** To switch languages, close Bruma, change the language in Horizon’s **Options → Language**, apply the change and reopen Bruma. Spanish variants use Spanish. English and other languages use English. Project descriptions and release notes stay in their original language.

1. **Close the game** and back up your worlds. If you’re upgrading, move older copies of Bruma out of both `horizon-mods` and `horizon-native-mods`. Leave your other mods in place.
2. **[Download bruma.hmod](https://github.com/Mauroleki/Bruma-Horizon/raw/refs/heads/main/bruma.hmod)** and do not extract it. The package includes the Rust source code, assets, license and dependency lockfile. Horizon compiles it locally.
3. **Open the game folder.** For the default instance, press **Win + R**, paste `%APPDATA%\horizon` and press **Enter**. For a custom instance, open its game folder instead.
4. **Place the file** in `horizon-native-mods`. Create the folder if it’s missing. You should have one copy at `horizon-native-mods\bruma.hmod`.
5. **Enable Bruma** in Horizon Launcher. Select the instance and build `0342a42`, then turn on **Bruma** in the installed mods list. The launcher may ask to download Rust and the SDK. Native mods run with your Windows account’s permissions, so review the included source and dependencies before granting access.
6. **Launch Horizon** and wait for compilation to finish. Look for **Bruma** at the top left of the title screen, or press **F8** in a world. Use **Ctrl+F** to search and **Esc** to go back.

**If Bruma doesn’t appear**, check the instance, folder and mod toggle. If the launcher reports an SDK mismatch, select build `0342a42` or use a Bruma release made for your build.

Browse Modrinth for shaders, resource packs and data packs. The **Mods** tab uses Horizon’s catalog. Restart the client after installing a mod. For data packs, return to the title screen and select a closed local world.

## Instalación (Español)

**Bruma 0.4.0** · Windows x64 · Horizon 26.4.1 nightly `0342a42` · Horizon Launcher 0.2.144 · API 0.2

**Idioma automático.** Para cambiar de idioma, cierra Bruma, elige el idioma en **Opciones → Idioma** de Horizon, aplica el cambio y vuelve a abrir Bruma. Todas las variantes de español usan español. Para inglés y otros idiomas se usa inglés. Las descripciones y notas de cada proyecto conservan el idioma original.

1. **Cierra el juego** y haz una copia de seguridad de tus mundos. Si vas a actualizar, mueve las copias anteriores de Bruma fuera de las carpetas `horizon-mods` y `horizon-native-mods`. Deja los demás mods en su sitio.
2. **[Descarga bruma.hmod](https://github.com/Mauroleki/Bruma-Horizon/raw/refs/heads/main/bruma.hmod)** y consérvalo sin descomprimir. El paquete incluye el código fuente en Rust, los recursos, la licencia y el archivo de bloqueo de dependencias. Horizon lo compila en tu equipo.
3. **Abre la carpeta del juego.** Para la instancia predeterminada, pulsa **Win + R**, pega `%APPDATA%\horizon` y pulsa **Enter**. Si usas otra instancia, abre su propia carpeta del juego.
4. **Coloca el archivo** en `horizon-native-mods`. Crea la carpeta si falta. Debe quedar una sola copia en `horizon-native-mods\bruma.hmod`, sin descomprimir.
5. **Activa Bruma** en Horizon Launcher. Selecciona la instancia y la compilación `0342a42`, luego activa **Bruma** en la lista de mods instalados. El launcher puede pedirte que descargues Rust y el SDK. Los mods nativos se ejecutan con los permisos de tu usuario de Windows. Revisa el código incluido y las dependencias antes de autorizarlos.
6. **Inicia Horizon** y espera a que termine la compilación. Busca **Bruma** arriba a la izquierda en la pantalla de título o pulsa **F8** dentro de un mundo. Usa **Ctrl+F** para buscar y **Esc** para volver.

**Si Bruma no aparece**, revisa la instancia, la carpeta y el interruptor del mod. Si el launcher indica que el SDK es incompatible, selecciona la compilación `0342a42` o usa una versión de Bruma adaptada a tu compilación.

## Versions / Versiones

- **[0.4.0](https://github.com/Mauroleki/Bruma-Horizon/raw/refs/heads/main/bruma.hmod)** · Automatic English and Spanish UI / Interfaz automática en inglés y español.
- [0.3.1](https://github.com/Mauroleki/Bruma-Horizon/raw/9cada052451c71a1403d0a805a99d95cad728261/bruma.hmod) · Previous Spanish UI / Versión anterior en español.

Keep only one copy of Bruma installed. / Conserva una sola copia de Bruma instalada.

## Uso

La búsqueda local reconoce vocales con o sin tilde. Por ejemplo, «oceano» encuentra «Océano». Al ordenar por relevancia en Horizon, el título exacto aparece antes que los títulos que empiezan igual.

- Abre Bruma desde el título, la pausa o **F8** durante la partida. La tecla se cambia en **Opciones → Controles → Asignación de teclas**. En un servidor el mundo sigue avanzando.
- Esc vuelve un nivel. La rueda desplaza el panel bajo el puntero. Usa el buscador o Ctrl+F, las casillas y el desplegable de orden. El orden alfabético de Modrinth se aplica a los resultados cargados. Para ver versiones antiguas cambia el filtro del juego. Esto no elimina los controles de compatibilidad.
- Pulsa una tarjeta para leer la ficha. En **Galería** amplía una imagen y pasa a la siguiente con las flechas o la rueda. En **Versiones** puedes revisar compatibilidad, tamaño y dependencias. Si las notas son largas, pulsa **Ver cambios** para desplegarlas. Abrir enlaces externos requiere confirmación.
- **Instalados** distingue los archivos gestionados de los manuales. **Seleccionado** indica una preferencia guardada. **Activo** usa la información de la sesión del motor. Un archivo instalado puede necesitar activación o reinicio.
- En **Actualizaciones** marca los recursos y revisa los cambios antes de confirmar. Los mods y los datos se confirman individualmente. **Resultados** permite reintentar los fallos. Puedes cerrar el catálogo durante la descarga. Mantén el cliente abierto hasta que termine.

## Aplicar los cambios

| Contenido | Acción |
| --- | --- |
| Texturas | Desde el título, **Abrir recursos**. En partida, **Opciones → Paquetes de recursos**. Elige el paquete y pulsa **Aceptar**. |
| Shaders | Desde el título, **Abrir gráficos**. En partida, **Opciones → Gráficos**. Sigue por **Shaders → Paquetes de shaders**. Selecciona el archivo. Vuelve a seleccionarlo si acabas de actualizarlo. |
| Datos | Instala desde el título y elige un mundo local cerrado. Se crea un ZIP en `backups\` y se comprueba que contenga `level.dat`. Vuelve a abrir el mundo y usa `/datapack list` si tienes permiso. |
| Mods | Revisa el autor y las dependencias. Reinicia desde el launcher. Los mods nativos pueden exigir consentimiento y una nueva compilación. |

## Alcance y compatibilidad

- Bruma consulta el índice de Horizon y la API pública de Modrinth. Las instalaciones oficiales se hacen con el launcher de `%LOCALAPPDATA%\Programs\Horizon Launcher\`. La carpeta del cliente debe identificar una única instancia Horizon registrada.
- Los shaders Iris y OptiFine son experimentales en Horizon. Para la versión más reciente se prefiere el launcher. Antes de instalar por primera vez puedes elegir otra versión compatible del shader en Modrinth. En ese caso Bruma comprueba origen, proyecto, versión, tamaño, SHA-512 y estructura del ZIP antes de instalarlo. Solo se actualiza con el gestor original. El tamaño de un ZIP directo está limitado a 128 MiB.
- Los paquetes con funciones de otros mods y algunos datos pueden funcionar parcialmente. Se conservan los títulos, imágenes, textos de autores, nombres de archivos y notas del proveedor en el idioma publicado.
- CurseForge no está habilitado. El launcher lo anuncia como pendiente y Bruma no lleva una clave de acceso. Los mods se limitan al catálogo de Horizon. Bruma no ejecuta JAR de Fabric.
- Las barras con porcentaje usan bytes medidos y el tamaño publicado. Cuando la operación oficial no expone esos datos, se indica la fase real. Si la instancia está ocupada, termina la operación que la bloquea y reintenta.
- Si falta el índice local, pulsa **Recargar** con conexión. Los datos gestionados por el launcher quedan en `mod-browser.json`. Los ZIP directos y los paquetes de datos que Bruma verifica se registran en `bruma\instalados.json`. La caché de imágenes vive en memoria. Cerrar Bruma libera sus texturas.

## Reversión

Con el juego cerrado, desactiva Bruma en el launcher y mueve el archivo fuera de las dos carpetas de mods. Inicia la versión normal de Horizon. Si quieres recuperar una versión previa, restaura únicamente su copia en la ruta original. Los recursos descargados y respaldos se conservan. Para desactivar recursos usa los selectores del juego. Puedes revisar el permiso de código nativo en los ajustes del launcher.

## Código y referencias

Licencia MIT para el código de Bruma. Los recursos de cada proyecto pertenecen a sus autores y se consultan bajo demanda. La referencia de diseño es [Resourcify](https://github.com/DeDiamondPro/Resourcify). Consulta también el [SDK de Horizon](https://github.com/horizon-rust/horizon/tree/0342a42bd8279d6d5ba4b06ef6f3271b797f5667/docs/modding), el [catálogo oficial](https://playhorizon.dev/docs/mods) y la [API de búsqueda de Modrinth](https://docs.modrinth.com/api/operations/searchprojects/).
