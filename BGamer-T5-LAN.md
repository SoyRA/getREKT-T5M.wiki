<p align="center"><a href="https://www.youtube.com/watch?v=Yw0B9dlMhgA"><img src="https://img.youtube.com/vi/Yw0B9dlMhgA/maxresdefault.jpg" alt="YT-Video" width="854" height="480"></img></a></p>

- El vídeo se hace como si venís de Steam, donde solo te faltaría getREKT y los DLC.
  - Pero con la particularidad de que usarás esa misma copia de Steam para usar getREKT, LinkerMod y BGamer sin perder el acceso al juego original (o sea, una sola copia para todo sin necesidad de copiarla en otro lado).

***

<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> <b>BGamer T5 LAN</b> modifica tus archivos del juego base, sigue leyendo para saber cuáles!<br>
&nbsp;&nbsp;<b>*</b> La idea es que lo uses para jugar de forma <b>Offline + LAN</b> hasta que <b>getREKT</b> implemente dicha posibilidad (la de jugar Offline) en <b>T5M</b>.</p>
</blockquote>

# BGamer (T5 LAN)
![Status](https://img.shields.io/badge/Status-Offline-red.svg) ![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey.svg)
- **T5 LAN** es el proyecto de **BGamer** para poder jugar al **Call of Duty: Black Ops** (con el nombre en clave (oficial) de **T5**) de forma completamente **OFFLINE** y **LAN**.

## Aviso
- **BGamer T5 LAN** modifica tus archivos del juego base, sigue leyendo para saber cuáles!
  - La idea es que lo uses para jugar de forma **Offline + LAN** hasta que getREKT T5M implemente dicha posibilidad (la de jugar Offline).
- Necesitas del **juego completo** juntos con sus **[DLC](../wiki/Preguntas-Frecuentes#necesito-los-dlc-para-jugar)**, o no funcionará.
- Obviamente, **getREKT T5M** y **BGamer T5 LAN** no tienen nada que ver entre ellos. No debes pedir soporte sobre BGamer en getREKT, como tampoco debes pedir soporte de getREKT en BGamer.

## Tabla de Contenidos
- [Archivos que se modificarán / agregarán](../wiki/BGamer-T5-LAN#archivos-que-se-modificarán--agregarán)
- [Proceso de Instalación](../wiki/BGamer-T5-LAN#proceso-de-instalación)
- [Crear una partida](../wiki/BGamer-T5-LAN#crear-una-partida)
- [Unirse a una partida](../wiki/BGamer-T5-LAN#unirse-a-una-partida)
- [Preguntas Frecuentes](../wiki/BGamer-T5-LAN#preguntas-frecuentes)
  - [¿Puedo tener Steam y BGamer al mismo tiempo?](../wiki/BGamer-T5-LAN#puedo-tener-steam-y-bgamer-al-mismo-tiempo)
  - [¿Qué hace el Start Hostmode?](../wiki/BGamer-T5-LAN#qué-hace-el-start-hostmode)
  - [¿Qué significa el Nickname?](../wiki/BGamer-T5-LAN#qué-significa-el-nickname)
  - [¿Qué significa el Host IP?](../wiki/BGamer-T5-LAN#qué-significa-el-host-ip)
  - [¿Qué significa el Your IP?](../wiki/BGamer-T5-LAN#qué-significa-el-your-ip)
  - [¿Qué significa el GameID?](../wiki/BGamer-T5-LAN#qué-significa-el-gameid)
  - [¿Cómo puedo usar el Dedicated Server?](../wiki/BGamer-T5-LAN#cómo-puedo-usar-el-dedicated-server)
  - [¿Cómo puedo usar la Lista de Amigos?](../wiki/BGamer-T5-LAN#cómo-puedo-usar-la-lista-de-amigos)
  - [¿Debo permitir el juego en el Firewall y abrir los Puertos?](../wiki/BGamer-T5-LAN#debo-permitir-el-juego-en-el-firewall-y-abrir-los-puertos)
  - [¿Cómo puedo guardar mis estadísticas?](../wiki/BGamer-T5-LAN#cómo-puedo-guardar-mis-estadísticas)
  - [¿Por qué me sale un error diciendo "No tienes este mapa" si realmente tengo todos los mapas?](../wiki/BGamer-T5-LAN#por-qué-me-sale-un-error-diciendo-no-tienes-este-mapa-si-realmente-tengo-todos-los-mapas)
  - [Mi pregunta y/o problema no aparece ¿qué puedo hacer?](../wiki/BGamer-T5-LAN#mi-pregunta-yo-problema-no-aparece-qué-puedo-hacer)

## Archivos que se modificarán / agregarán
**[`^        VOLVER ARRIBA        ^`](#tabla-de-contenidos)**
<ul>
<li>
<code>bgt5launcher.exe</code><sup>[1]</sup>
<li>
<code>BlackOps.exe</code><sup>[2]</sup>
</li>
<li>
<code>BlackOpsMP.exe</code><sup>[3]</sup>
</li>
<li>
<code>dwkey.dat</code><sup>[4]</sup>
</li>
<li>
<code>bgData</code><sup>[5]</sup>
</li>
<li>
<code>bgt5.dll</code><sup>[6]</sup>
</li>
<li>
<code>bgT5lms.dll</code><sup>[7]</sup>
</li>
<li>
<code>steam_api.dll</code><sup>[8]</sup>
</li>
<li>
<code>bgset.ini</code><sup>[9]</sup>
</li>
<li>
<code>steamAPI.log</code><sup>[10]</sup>
</li>
</li>
</ul>
<p><sup>[1] El Lanzador de BGamer T5 LAN, archivo que se agregará y que no toca tus archivos del juego.<br>
[2] <b>Archivo del juego original que se modificará!</b><br>
[3] <b>Archivo del juego original que se modificará!</b><br>
[4] Archivo para el Servidor Dedicado, <b>puede ser que reemplace a un archivo original!</b><br>
[5] Carpeta de BGamer T5 LAN que tendrá tus datos de jugador, carpeta que se agregará y que no toca tus archivos del juego.<br>
[6] Utilizado por BGamer T5 LAN, archivo que se agregará y que no toca tus archivos del juego.<br>
[7] Utilizado por BGamer T5 LAN, archivo que se agregará y que no toca tus archivos del juego.<br>
[8] <b>Archivo del juego original que se modificará!</b><br>
[9] Utilizado por BGamer T5 LAN, archivo que se agregará y que no toca tus archivos del juego.<br>
[10] Archivo generado tras iniciar el juego o el servidor dedicado, y que no toca tus archivos del juego.<br>
&nbsp;&nbsp;<b>*</b> Ten en cuenta que se agregarán y/o editarán otros archivos/carpetas, como el <code>main\server.cfg</code> y la carpeta <code>players</code>.</sup></p>


## Proceso de Instalación
**[`^        VOLVER ARRIBA        ^`](#tabla-de-contenidos)**
1. Ve a donde tienes el juego base (`steamapps\common\Call of Duty Black Ops`) y haz una **copia de seguridad** de los archivos que se modificarán.
    - O bien, copia toda la carpeta del juego base a otro lugar (como `C:\Juegos\CoD BO`) y no tendrás que preocuparte por tus archivos del juego original...dado que necesitarás de los DLC.
2. Descarga el [BGamer-T5-LAN.zip](https://mega.nz/file/91klzCpT#U9OfVqkMbzfbPHPMdl4CtYT5Hx9z4QoQi-DvEIBXa70) ([Checkshum.md5](https://ybin.me/p/727add3658e01650#wOATQtfDhILYvxoasINOaj9HhJ1MyzFvVbPlRy5IqFI=)) y extrae su contenido en donde tienes el CoD: BO.
    - Originalmente lo puedes descargar en [CabConModding](https://cabconmodding.com/threads/call-of-duty-black-ops-1-bgamer-t5-lan-offline-client-v0-7.6446/), en mi caso le he sumado los .exe y el dwkey.dat de la v0.1.1 y ya.
3. Ejecuta el `bgt5launcher.exe` como administrador, la primera vez te saldrá un mensaje de que generó tu GameID (si todo está bien) y luego de darle a **Aceptar** tendrás el Launcher abierto.
4. Escribe el nombre que quieres tener en **Nickname:**, luego en **Host IP:** pon la IP a la que quieras conectar (en caso de jugar solo, usa la tuya) y haz click en **Start Hostmode** (ya sea para jugar solo o en caso de que quieras ser el host).
5. Haz click en **Singleplayer** para iniciar el SP / ZM o en **Multiplayer** para iniciar el MP.
    - La opción de **Dedicated Server** es para el MP y es muy raro que la quieras usar.
6. Listo, ahora sigue leyendo más abajo por si quieres crear una partida (o jugar solo, es lo mismo), unirte a una, etc.

## Crear una partida
**[`^        VOLVER ARRIBA        ^`](#tabla-de-contenidos)**
<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> No hagas una partida (para jugar con los demás) si tienes bajones de FPS y esas cosas, dado que afectarás al resto.<br>
&nbsp;&nbsp;<b>*</b> Si tenes 1 Gbps simétrico, 1 ms con todo el mundo, blablabla, pero pocos FPS y problemas de rendimiento, afectarás a todos.</p>
</blockquote>

- **MODO MULTIJUGADOR**
  - Haz click en **JUGAR**.
  - Haz click en **PARTIDA PRIVADA** o en **INSTRUCCIÓN** (depende de lo que quieras jugar).
  - Configurar todo a tu gusto y luego inicia la partida.
  - Pulsa <kbd>ESC</kbd>, haz click en **AMIGOS**, luego en el nombre de tu amigo y dale a **Invitar a partida**.
  - Listo. :P
- **MODO ZOMBIS**
  - Haz click en **ZOMBIS**
  - Haz click en **CONECTADO** y luego en **Privacidad/Preferencias búsqueda** para ponerlo así:
    - **PRIVACIDAD DEL GRUPO**: ABIERTA
    - **PREFER. DE BÚSQUEDA**: PREDETER.
  - Haz click en **PARTIDA PRIVADA** y selecciona el mapa que quieras.
  - Haz click en **Amigos**, haz click en el nombre de tu amigo y dale a **Invitar a partida**.
  - Una vez que se una tu amigo, dale a **INICIAR PARTIDA**.

## Unirse a una partida
**[`^        VOLVER ARRIBA        ^`](#tabla-de-contenidos)**
- **MODO MULTIJUGADOR**
  - Haz click en **Amigos** y ve a la pestaña **INVITACIONES DE JUEGO**.
  - Espera a que el Host te invite a la partida, no te aparecerá nada pero si un botón que dice **Aceptar invitación de juego** (el cual presionarás).
  - Listo, si todo esta bien verás que estas dentro de la partida del Host.
- **MODO ZOMBIS**
  - Haz click en **ZOMBIS**
  - Haz click en **CONECTADO** y luego en **Amigos** ve a la pestaña **INVITACIONES DE JUEGO**.
  - Espera a que el Host te invite a la partida, no te aparecerá nada pero si un botón que dice **Aceptar invitación de juego** (el cual presionarás).
  - Listo, si todo esta bien verás que estas en la sala con el Host.

## Preguntas Frecuentes
**[`^        VOLVER ARRIBA        ^`](#tabla-de-contenidos)**
### ¿Puedo tener Steam y BGamer al mismo tiempo?
- Lamentablemente no, dado que [algunos archivos serán reemplazados](../wiki/BGamer-T5-LAN#archivos-que-se-modificarán--agregarán).
  - Te tocará hacer una copia del juego en otro lado e instalar todo ahí.
    - Especialmente si no tienes los [DLC](../wiki/Preguntas-Frecuentes#necesito-los-dlc-para-jugar), dado que son obligatorios en este Proyecto.
- La otra opción es que hagas un **Enlace Simbólico**.
  - Ya sea con el _Símbolo del sistema_ usando `MKLINK` o con programas como [Link Shell Extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html).
    - Aquí tienes un [vídeo tutorial](https://www.youtube.com/watch?v=Yw0B9dlMhgA) que hice al respecto.

### ¿Qué hace el Start Hostmode?
- Al estar desactivado (**not active!**), significa que iniciarás el Singleplayer o el Multiplayer, para conectarte a la IP que has puesto en **Host IP** (ya sea manual o automáticamente).
- Al estar activado (**activated!**), significa que iniciarás el Singleplayer o el Multiplayer, para ser el host de la partida (incluso si juegas solo, activa esta opción).

### ¿Qué significa el Nickname?
- Ahí escribirás el nombre que quieras tener dentro del juego (aunque juegues solo, pon un nombre).

### ¿Qué significa el Host IP?
- Es la IP del quien hará de Host.
  - Host: Pones tu propia IP ahí.
  - El quien quiera conectar: Pones la IP del Host ahí.

### ¿Qué significa el Your IP?
- Detecta y dice tu IP Interna.
  - Si haces click en el número de la IP (y no en el texto de "Your IP:"), se pondrá automáticamente en el campo de **Host IP**.

### ¿Qué significa el GameID?
- Es el ID que te identifica como jugador y que almacenará las estadísticas para tal ID.
  - Si haces click, podrás cambiarlo. Ya sea por uno nuevo o por el que tenías antes (así puedes recuperar tus datos guardados).

### ¿Cómo puedo usar el Dedicated Server?
- No pienso explicar mucho al respecto, dado que la idea es que estés usando esto para jugar Solo, Offline y (como mucho) en LAN (físicamente, y sin Internet).
  - Pero improvisa un poco...sabes que tienes un **.bat** y un **.cfg** para el T5M, que podrás usar y editar para usarlo aquí.

### ¿Cómo puedo usar la Lista de Amigos?
- Sólo el host puede ver en su lista de amigos a todos los jugadores que están conectados al servidor.
  - Los Clientes se añaden automáticamente.

### ¿Debo permitir el juego en el Firewall y abrir los Puertos?
- Obviamente si, pero en la mayoría de casos solo es suficiente con permitir el juego en el Firewall y listo.

### ¿Cómo puedo guardar mis estadísticas?
- Debes conservar la carpeta **bgData** y el archivo **bgset.ini** (por el **GameID**).
  - También puede interesarte la carpeta **players** porque estará tu configuración gráfica, sonido, controles, partidas guardadas, etc.

### ¿Por qué me sale un error diciendo "No tienes este mapa" si realmente tengo todos los mapas?
- Si te aparece [este error](https://i.imgur.com/P58m5JQ.png) en el **Multiplayer** solamente al jugar en **PARTIDA PRIVADA**, haz esto:
  - Cierra el juego y el Launcher.
  - Vuelve a iniciar el Launcher y asegurate de que tu **GameID** es de 10 digitos (ni más ni menos).
  - Luego haz click en **Start Hostmode** y luego en **Dedicated Server**.
    - Dale a Aceptar al cartel de Info que te saldrá.
  - Una vez iniciado el servidor, escribe `map mp_nuked`.
  - Ahora haz click en **Multiplayer**, vete a **JUGAR** y luego a **EXPLORAR SERVIDORES**.
  - Se supone que veas tu servidor, únete y espera a que cargue.
    -  Reinicia los **Filtros** y dale a **Actualizar** en caso de que no aparezca.
  - Una vez cargado, elige una clase y listo.
    - Ya puedes **ABANDONAR PARTIDA** y todo funcionará bien a partir de ahora.

### Mi pregunta y/o problema no aparece ¿qué puedo hacer?
- Chico, he escrito esto para que lo usen temporalmente y eso...no esperes mucho. :c
  - Puedes intentar pedir ayuda en el tema de [BGamer T5 LAN en CabConModding](https://cabconmodding.com/threads/call-of-duty-black-ops-1-bgamer-t5-lan-offline-client-v0-7.6446/).
    - Si luego quieres que lo agregue y eso, me avisas y ya...dado que he hecho bastante me parece. xd