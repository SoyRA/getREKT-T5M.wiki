## Requisitos
Tanto el Cliente como el Servidor necesitan cumplir los mismos requisitos para poder tener T5M y que este funcione sin problemas.

- Conexión a Internet.
- Una copia del [Call of Duty: Black Ops](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar) ([no es obligatorio los DLC](../wiki/Preguntas-Frecuentes#necesito-los-dlc-para-jugar)).
  - Además del [Visual C++ 2010 Redistributable](https://www.microsoft.com/es-ar/download/details.aspx?id=5555) y [DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-us/download/details.aspx?id=8109) que vienen con el juego de Steam (y se instalan si has iniciado el juego por Steam tras instalar / verificar el juego).
- Registrarse en [getREKT](http://getrektby.us/).
- Permitir **t5m.exe**, **BlackOps.exe** y **BlackOpsMP.exe** en el Firewall de Windows (y en cualquier otro Firewall que tengas en uso).
- Leer todo para no cometer errores, preferiblemente leer (y comprender) antes de hacer.

### Aviso
- T5M no edita tus archivos del juego, así que puedes [tener el juego de Steam y T5M en la misma carpeta](../wiki/Preguntas-Frecuentes#puedo-tener-el-juego-de-steam-y-t5m-en-la-misma-carpeta) y no preocuparte por algún [tipo de ban](../wiki/Preguntas-Frecuentes#puedo-tener-vac-o-game-ban-por-usar-t5m).
- Puedes leer esta guía (en inglés) que contiene una pequeña explicación de lo que es T5M, su instalación, etc: [RektT5M_for_dumbasses.pdf](https://cdn.discordapp.com/attachments/567732083305218052/579140206842609664/RektT5M_for_dumbasses.pdf)

## Proceso de Instalación
Suponiendo que ya tienes el juego base y sus DLCs (opcional)...puedes continuar leyendo. :P 

1. Ve a donde tienes el juego base (**\steamapps\common\Call of Duty Black Ops**) y crea una carpeta llamada **getREKT**.
2. Descarga el [t5m.exe](https://cdn.discordapp.com/attachments/567732083305218052/584071857070800905/t5m.exe) y muevelo a la carpeta **getREKT** que has creado.
3. Ejecuta **t5m.exe** como administrador y espera a que descarguen todos los archivos necesarios.
4. Selecciona la carpeta donde tienes el juego base instalado (**\steamapps\common\Call of Duty Black Ops**).
5. Escribe tu usuario y contraseña que has usado al registrarte en [getREKT](http://getrektby.us/).
6. Si todo está bien, se te iniciará el **Modo Individual** / **Zombis** y listo (lee [esto](../wiki/Preguntas-Frecuentes#cómo-puedo-iniciar-el-modo-multijugador) para iniciar el **Modo Multijugador**).

## Colores
Puedes poner tu nombre, nombre del servidor, etc. en uno de los 17 colores posibles que hay!
- ^1  =  Rojo
- ^2  =  Verde
- ^3  =  Amarillo
- ^4  =  Azul
- ^5  =  Cyan
- ^6  =  Rosa
- ^7  =  Blanco (por defecto)
- ^8  =  Gris
- ^9  =  Marrón
- ^0  =  Negro
- ^;  =  Verde Oscuro
- ^:  =  Rojo Oscuro
- ^@  =  Naranja Oscuro
- ^=  =  Azul Claro
- ^>  =  Gris Claro
- ^<  =  Naranja
- ^?  =  Púrpura

## Crear una partida
<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> No hagas una partida (para jugar con los demás) si tienes bajones de FPS y esas cosas, dado que afectarás al resto.<br>
<b>-</b> Si tenes 1 Gbps simétrico, 1 ms con todo el mundo, blablabla, pero pocos FPS y problemas de rendimiento, afectarás a todos.</p>
</blockquote>

- **MODO MULTIJUGADOR**
  - Primero debes haber hecho todo el [Proceso de Instalación](../wiki/Cliente#proceso-de-instalación)
    - Si quieres crear un Servidor Dedicado, lee la guía [aquí](../wiki/Servidor).
  - Haz click en **PLAY**
  - Haz click en **PRIVATE MATCH**
  - Configurar todo a tu gusto y dale a **START MATCH** cuando estés listo.
  - Una vez cargado el mapa, dile a tu amigo que se conecte [abriendo la consola](https://images2.imgbox.com/86/13/FxvvV4lo_o.jpg) (puede que primero deba ir a **SETTINGS** -> **GAME** -> **ENABLE CONSOLE**: YES) y luego escriba **/connect IP**
    - Si tienen problemas para unirse, es posible que deban abrir el puerto **3074** (el quien sea host, que verifique el puerto en uso escribiendo **net_port** en la consola) en **TCP** y **UDP** (o jugar en LAN físicamente, o con programas como [Hamachi](https://www.vpn.net/)).
- **MODO ZOMBIS**
  - Primero debes haber hecho todo el [Proceso de Instalación](../wiki/Cliente#proceso-de-instalación)
  - Haz click en **ZOMBIES**
  - Haz click en **ONLINE** y luego en **Party Privacy / Search Preferences** para ponerlo así:
    - **PARTY PRIVACY**: OPEN
    - **SEARCH PREFERENCES**: DEFAULT
  - Haz click en **FIND MATCH** y selecciona el mapa que quieren jugar, luego espera hasta que tu y tu amigo estén juntos.
  - Listo, ahora deben darle a **READY UP** para que inicie la partida.
    - La otra es que [sean amigos](../wiki/Preguntas-Frecuentes#cómo-puedo-agregar-amigos) y vayan a **PRIVATE MATCH** para invitarse ahí.
    - Si tienen problemas para encontrarse / unirse, es posible que deban abrir el puerto **28960** (el quien sea host, que verifique el puerto en uso escribiendo **net_port** en la consola) en **TCP** y **UDP** (o jugar en LAN físicamente, o con programas como [Hamachi](https://www.vpn.net/)).