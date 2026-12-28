# Bruma for Horizon

**[Download bruma.hmod](https://github.com/Mauroleki/Bruma-Horizon/raw/refs/heads/main/bruma.hmod)** · [English setup](#quick-start) · [Guía en español](#guía-en-español)

Bruma is an in-game resource browser for Horizon, written in Rust. I built it to bring the experience of DeDiamondPro’s [Resourcify](https://github.com/DeDiamondPro/Resourcify) to Horizon. Press **F8** to browse Horizon mods, explore shaders and packs, preview screenshots, and check for updates. The interface is currently in Spanish.

[![Bruma showing the Horizon shader catalog with category filters and installed and active shaders](screenshots/horizon-shaders.png)](screenshots/horizon-shaders.png)

## Screenshots

| Browse resource packs on Modrinth | Check a Horizon mod before installing |
| --- | --- |
| [![Modrinth resource packs filtered by game version and category](screenshots/resource-packs.png)](screenshots/resource-packs.png) | [![Zoom mod details, controls, author, and install button](screenshots/mod-details.png)](screenshots/mod-details.png) |
| **Compare shader versions** | **Choose which updates to install** |
| [![ReVespera VXPT shader versions with game compatibility and file sizes](screenshots/shader-versions.png)](screenshots/shader-versions.png) | [![Bruma showing available shader updates and selected projects](screenshots/updates.png)](screenshots/updates.png) |

*Captured in Bruma 0.3.0. Click any screenshot for the full image. Project artwork belongs to the respective creators.*

## Quick start

**Bruma 0.3.1** supports Windows x64, Horizon 26.4.1 nightly `0342a42` and Horizon Launcher 0.2.138. Other builds may require a different SDK.

1. Close the game and back up your worlds. Move older copies of Bruma out of both mod folders.
2. Download [bruma.hmod](https://github.com/Mauroleki/Bruma-Horizon/raw/refs/heads/main/bruma.hmod) and put it in `%APPDATA%\horizon\horizon-native-mods\` without extracting it. For a custom instance, use its own game folder.
3. Enable **Bruma** in the launcher’s installed mods list. Horizon compiles it locally and may ask to download Rust and the SDK. Native mods run with your Windows account’s permissions. Review the source inside the package before enabling it.
4. Launch the game. Open **Bruma** from the title or pause menu, or press **F8** while playing. Use **Ctrl+F** to search and **Esc** to go back.

For shaders, resource packs and data packs, you can browse Modrinth. The **Mods** tab uses Horizon’s catalog. Restart the client after installing a mod. For data packs, return to the title screen and select a closed local world.

## Guía en español

Buscá e instalá mods, shaders y paquetes de recursos desde el juego. Abrí Bruma con **F8** o desde el menú de pausa.

**[Descargar bruma.hmod](https://github.com/Mauroleki/Bruma-Horizon/raw/refs/heads/main/bruma.hmod)** · Windows x64 · Horizon 26.4.1 · nightly `0342a42`

En la versión 0.3.1, la búsqueda local reconoce vocales con o sin tilde. Por ejemplo, «oceano» encuentra «Océano». Al ordenar por relevancia en Horizon, el título exacto aparece antes que los títulos que empiezan igual.

Mod nativo de cliente en Rust para Windows x64. Para Horizon 26.4.1, nightly `0342a42`, API 0.2 y launcher 0.2.138. El archivo `bruma.hmod` contiene el código fuente, los recursos, la licencia y el bloqueo de dependencias. Horizon lo compila con su propio Rust. No hay una aplicación que abrir por separado.

## Instalación

1. Cierra el juego y respalda tus mundos. En la instancia predeterminada, revisa `%APPDATA%\horizon\horizon-mods\` y `%APPDATA%\horizon\horizon-native-mods\`. Si hay una copia anterior de Bruma, guárdala fuera de ambas carpetas. Conserva los demás mods, mundos y ajustes.
2. Deja **un solo** `bruma.hmod` sin extraer en `%APPDATA%\horizon\horizon-native-mods\`. Crea la carpeta si falta. Para otra instancia usa su propia carpeta de juego.
3. Abre Horizon Launcher, elige la instancia y su lista de mods instalados. Activa el interruptor local de **Bruma**. Un archivo copiado a mano puede aparecer apagado. Comprueba que esté seleccionada la compilación del 25 de diciembre de 2026, `0342a42`.
4. El launcher puede pedir permiso de código nativo y la descarga de Rust y del SDK. Revisa el origen del mod y sus dependencias antes de decidir. El código nativo se compila y ejecuta con los derechos de tu usuario de Windows. Bruma no otorga permisos ni cambia esa preferencia.
5. Inicia el juego desde el launcher y deja que termine la compilación. Comprueba que aparece **Bruma** arriba a la izquierda del título. Si el launcher informa de un SDK distinto, usa la versión indicada o vuelve a compilar una edición adaptada a esa versión. Cambiar solo el número del manifiesto no adapta el código.

## Uso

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
- Los paquetes con funciones de otros mods y algunos datos pueden funcionar parcialmente. La interfaz está en español. Se conservan los títulos, imágenes, textos de autores, nombres de archivos y notas del proveedor en el idioma publicado.
- CurseForge no está habilitado. El launcher lo anuncia como pendiente y Bruma no lleva una clave de acceso. Los mods se limitan al catálogo de Horizon. Bruma no ejecuta JAR de Fabric.
- Las barras con porcentaje usan bytes medidos y el tamaño publicado. Cuando la operación oficial no expone esos datos, se indica la fase real. Si la instancia está ocupada, termina la operación que la bloquea y reintenta.
- Si falta el índice local, pulsa **Recargar** con conexión. Los datos gestionados por el launcher quedan en `mod-browser.json`. Los ZIP directos y los paquetes de datos que Bruma verifica se registran en `bruma\instalados.json`. La caché de imágenes vive en memoria. Cerrar Bruma libera sus texturas.

## Reversión

Con el juego cerrado, desactiva Bruma en el launcher y mueve el archivo fuera de las dos carpetas de mods. Inicia la versión normal de Horizon. Si quieres recuperar una versión previa, restaura únicamente su copia en la ruta original. Los recursos descargados y respaldos se conservan. Para desactivar recursos usa los selectores del juego. Puedes revisar el permiso de código nativo en los ajustes del launcher.

## Código y referencias

Licencia MIT para el código de Bruma. Los recursos de cada proyecto pertenecen a sus autores y se consultan bajo demanda. La referencia de diseño es [Resourcify](https://github.com/DeDiamondPro/Resourcify). Consulta también el [SDK de Horizon](https://github.com/horizon-rust/horizon/tree/0342a42bd8279d6d5ba4b06ef6f3271b797f5667/docs/modding), el [catálogo oficial](https://playhorizon.dev/docs/mods) y la [API de búsqueda de Modrinth](https://docs.modrinth.com/api/operations/searchprojects/).
