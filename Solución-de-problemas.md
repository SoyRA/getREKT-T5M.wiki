## An error (7) while checking the bootstrapper version.
- Verifica si puedes acceder a [https://t5m.getrektby.us](https://t5m.getrektby.us).
  - En caso de que si, entonces verifica de permitir el `t5m.exe` en el **Firewall de Windows** (y en cualquier otro Firewall que tengas en uso).
  - En caso de que no, hay algo bloqueando la conexión (suponiendo que no hay reportes de que haya una caída general).

## The selected path does not contain a main\iw_00.iwd file.
- Tienes que seleccionar la carpeta donde tienes el **Juego Base**.
  - **NO** la carpeta de `getREKT` u otra cosa.
    - Si el fallo persiste, significa que te falta dicho archivo del juego base. Puedes intentar con [Verificar la integridad de los archivos del juego](../wiki/Preguntas-Frecuentes#cómo-puedo-repararverificar-mis-archivos-de-juego) o descargar de nuevo el juego leyendo [¿Qué versiones del juego puedo usar?](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar)

## Couldn't load library: binkw32.dll
- Elimina tu `t5m.ini` para que al iniciar el `t5m.exe` te pida seleccionar la carpeta donde tienes CoD: BO instalado.
  - Si el fallo persiste, significa que te falta dicho archivo del juego base. Puedes intentar con [Verificar la integridad de los archivos del juego](../wiki/Preguntas-Frecuentes#cómo-puedo-repararverificar-mis-archivos-de-juego) o descargar de nuevo el juego leyendo [¿Qué versiones del juego puedo usar?](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar)

## You have specified an incorrect username / password.
- Has puesto mal tu **Usuario** o **Contraseña**, recuerda que debes crearte una cuenta en [getREKT](https://getrektby.us/) y verificar tu cuenta con el correo que te han enviado.
  - Quizás debas eliminar tu `credentials.ini` en caso de que no te pregunte para poner tu usuario y contraseña.

## EXE_CANNOT_FIND_ZONE
- Suponiendo que tienes el `localization.txt` en la carpeta del **Juego Base**, y que su idioma (la primer línea de todas cuando lo abres) está presente en la carpeta `zone` (por ejemplo: `localization.txt` dice **Spanish** y tienes una carpeta `zone\Spanish`), es que tus archivos del juego están corruptos, prueba con [Verificar la integridad de los archivos del juego](../wiki/Preguntas-Frecuentes#cómo-puedo-repararverificar-mis-archivos-de-juego) o descargar de nuevo el juego leyendo [¿Qué versiones del juego puedo usar?](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar)

## Could not load image
- Tus archivos del juego están corruptos, prueba con [Verificar la integridad de los archivos del juego](../wiki/Preguntas-Frecuentes#cómo-puedo-repararverificar-mis-archivos-de-juego) o descargar de nuevo el juego leyendo [¿Qué versiones del juego puedo usar?](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar)

## Deleting Old content.getrektby.us/t5m/t5game.dll.xz failed (error 5)
- Tu juego sigue ejecutándose, asegurate de cerrarlo completamente.
- Ejecuta `t5m.exe` como administrador.
- Verifica que la carpeta del juego y de T5M no estén en solo lectura.
- Prueba en tener el juego y T5M en otra carpeta además de `C:\Users` o `C:\Program Files`. Es recomendado que tengas tu propia carpeta `C:\Juegos`.
  - Algo como: `C:\Juegos\CoD BO` para el juego base y `C:\Juegos\CoD BO\getREKT` para el T5M.

## IShellItem::GetDisplayName failed. HRESULT = 0x80070057
- Si el error te aparece tras seleccionar la carpeta del juego base, entonces deberás de generar tu propio `t5m.ini` en la carpeta `getREKT`.
  - No olvides de reemplazar `C:\Juegos\CoD BO` por la ruta donde tenes el **Juego Base**.
```ini
[Core]
GamePath=C:\Juegos\CoD BO

```

## Inicio el juego y la pantalla se queda en negro
- Puede deberse a varias razones:
  - Una mala instalación de T5M, [lee las instrucciones al completo](../wiki/Cliente).
  - La carpeta del Juego Base y/o getREKT están en solo lectura.
  - Escribiste mal tu usuario y/o contraseña, elimina tu **[credentials.ini](../wiki/Preguntas-Frecuentes#qué-significan-estos-archivos-de-t5m)** y prueba de nuevo.
  - No agregaste el `t5m.exe` a la lista de permitidos de tu Antivirus.
  - No instalaste los **[Redist](../wiki/Cliente#proceso-de-instalación)**.
  - Tu PC no es lo suficientemente buena para este juego.
  - Tu PC / LapTop está utilizando la GPU Interna en vez de la GPU Dedicada.

## Me sale un error diciendo "No tienes este mapa" cuando realmente tengo el mapa!
- Si te aparece [este error](https://i.imgur.com/P58m5JQ.png) en el **Multijugador** al jugar en **PARTIDA PRIVADA** y/o **INSTRUCCIÓN**, haz esto:
  - Reinicia el juego.
  - Vete a **JUGAR** y luego a **EXPLORAR SERVIDORES**.
  - Se supone que veas algún que otro servidor, únete y espera a que cargue.
    -  Reinicia los **Filtros** y dale a **Actualizar** en caso de que no aparezca ninguno.
  - Una vez cargado, elige una clase y listo.
    - Ya puedes **ABANDONAR PARTIDA** y todo funcionará bien a partir de ahora.

## El juego se crashea en el menú tras el mensaje: Obteniendo estadísticas / Fetching stats
- Lo más probable es que el servidor de redistribución del backend no haya devuelto tus estadísticas correctamente. Inténtalo de nuevo en unas horas o pide amablemente en Discord que las reinicien.
- Es probable que tus estadísticas estén corruptas, prueba con otro PC / Conexión y si eso no funciona, pide que tus estadísticas se restablezcan.

## Inicio T5M y me sale: There is an important update available. (...)
- Descarga la última versión del **[t5m.exe](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-%C3%BAltima-versi%C3%B3n-de-t5m)**.

## Unable to open data/.keep for writing.
- Cierra el `t5m.exe` completamente.
- Entra en la carpeta `data` y elimina el archivo `.keep`.

## Me sale un mensaje diciendo: Los servidores de CoD: BO no están disponibles y (...)
- Significa que el **Servidor Maestro de getREKT T5M** se encuentra **caído temporalmente**.

## Me sale un mensaje diciendo: Ha ocurrido un error al intentar conectar con el servidor
- Asegúrate de permitir `t5m.exe` en el **Firewall de Windows** (y en cualquier Firewall que tengas en uso).
  - Si eso no ayuda, probablemente sea problema con tus archivos del juego y deberás [Verificar la integridad de los archivos del juego](../wiki/Preguntas-Frecuentes#cómo-puedo-repararverificar-mis-archivos-de-juego) o descargar de nuevo el juego leyendo [¿Qué versiones del juego puedo usar?](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar)

## Me sale un mensaje diciendo: Conectando
- Asegúrate de permitir `t5m.exe` en el **Firewall de Windows** (y en cualquier Firewall que tengas en uso).
- Si tras dicho mensaje, te aparece "Los servidores de CoD: BO no están disponibles y (...)" significa que el **Servidor Maestro de getREKT T5M** se encuentra **caído temporalmente**.
  - Si eso no ayuda, probablemente sea problema con tus archivos del juego y deberás [Verificar la integridad de los archivos del juego](../wiki/Preguntas-Frecuentes#cómo-puedo-repararverificar-mis-archivos-de-juego) o descargar de nuevo el juego leyendo [¿Qué versiones del juego puedo usar?](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar)

## Me sale un mensaje diciendo: Descargando ajustes del juego...y no desaparece nunca!
- Reinicia el juego y prueba de nuevo, pero si pulsas <kbd>ESC</kbd> podés cerrar dicho mensaje.
  - Cerrar dicho mensaje manualmente, provocará que tus estadisticas, clases, etc. no se guarden.

## Entro a un servidor y estoy como Espectador, no puedo elegir clases ni nada!
1. [Abre la consola](../wiki/Preguntas-Frecuentes#cómo-puedo-abrir-la-consola).
2. Escribe `/disconnect`.
3. Vuelve a conectarte al mismo servidor, debería de funcionar sin problemas.

## Mis FPS están bloqueados en 60 ¿cómo los aumento?
- Desactiva **Sincronizar Imágenes** en las opciones gráficas del juego (lo mismo en el panel de tu GPU, figuraría como VSync o Sincronización Vertical).
- [Abre la consola](../wiki/Preguntas-Frecuentes#cómo-puedo-abrir-la-consola) y escribe `com_maxfps 125` (o el valor que quieras).
  - Es **MUY RECOMENDABLE** que límites con un valor de 1000/N. Por ejemplo: 1000/8 = 125, así que pondrás `com_maxfps 125`.

## Quiero conectar a mi propio servidor y no puedo!
- Suponiendo que tienes todo en orden, los puertos abiertos, etc...**ambos** usan el puerto **28960** por defecto. Así que deberás cambiar el `net_port` del **Servidor** a **28961** (o cualquier otro puerto disponible, que no sea 28960).
  - Obviamente, revisa el puerto que está usando el cliente y el servidor usando escribiendo `net_port` (y modifica el del servidor).