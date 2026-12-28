# NetBOR

**Juega mods de [OpenBOR](https://github.com/DCurrent/openbor) en línea con hasta 4 jugadores, en Windows y Linux.**

[**Descargar la última versión**](https://github.com/NoldorRanzou/NetBOR/releases/latest) · [Read in English](README.md)

NetBOR agrega juego en línea a OpenBOR, el motor para juegos de peleas callejeras (beat 'em up). Ábrelo, elige una sala y juega: no hay que instalar nada.

## Dos programas, para mods antiguos y nuevos

| Programa | Basado en | Para |
|---|---|---|
| **NetBOR3** | OpenBOR 3.0 Build 6391 | Mods hechos para OpenBOR 3.0 |
| **NetBOR4** | OpenBOR 4.0 Build 7735 | Mods hechos para OpenBOR 4.0 |

Si una sala usa el otro programa, NetBOR te ofrece cambiar y vuelve a entrar en la sala.

## Características

**Juego en línea**
- De 2 a 4 jugadores, con varios en el mismo PC si quieres. Cada mod decide cuántos pueden jugar.
- Windows y Linux pueden compartir una sala.
- El retraso de los botones se ajusta solo según la conexión, o puedes elegirlo a mano.
- Puedes entrar a una partida que ya empezó.
- Si se pierde la conexión, NetBOR intenta entrar otra vez por sí solo.
- Puedes mirar como espectador, y ocupar un lugar cuando se libere.

**Salas**
- Lista de salas dentro del juego, con ping, filtros y favoritas.
- Salas con contraseña, u ocultas de la lista.
- Puede abrir el puerto de tu router por sí solo (UPnP).
- Chat, y una tabla con los jugadores y su ping.

**Mods**
- Si no tienes el mod de la sala, puedes descargarlo del anfitrión.
- Comprueba que todos tengan exactamente el mismo mod.
- Puedes limitar la velocidad de descarga y de subida, o dejar de compartir tus mods.

**Orden en la sala**
- Votaciones para echar o silenciar a un jugador, reiniciar, cambiar de mod o ajustar el retraso. El anfitrión puede desactivarlas.
- El anfitrión puede echar, silenciar y bloquear jugadores.
- Si un jugador quiere terminar la partida de todos, el anfitrión tiene la última palabra.

**Y además**
- Graba tus partidas y vuelve a verlas.
- Actualizaciones automáticas, que puedes desactivar.
- Servidor dedicado sin ventana, que se actualiza solo cuando está vacío.
- Se puede abrir desde [NukemNet](https://nukemnet.com) (Windows).

## Cómo empezar

1. Descarga el ZIP de tu sistema desde la [última versión](https://github.com/NoldorRanzou/NetBOR/releases/latest), y extráelo completo en una carpeta normal.
2. Pon tus mods, los archivos `.pak`, en `v3/Paks` o `v4/Paks`. **NetBOR no incluye mods.**
3. Ábrelo:
   - **Windows:** `Play online - NetBOR3.bat` o `Play online - NetBOR4.bat`
   - **Linux:** `play-online-netbor3.sh` o `play-online-netbor4.sh`
4. Escribe tu nombre, y elige una sala o "Create a room" para crear la tuya.

Si nadie puede entrar en tu sala, abre el puerto UDP **27015** en tu router. El archivo `LEEME.txt` del ZIP explica las teclas, las votaciones y todo lo demás.

**Necesitas** Windows 10 u 11 de 64 bits, o Linux de 64 bits de 2018 o posterior con X11 o Wayland. Todos en la sala necesitan la misma versión de NetBOR.

Windows puede mostrar "Windows protegió su PC", porque el programa no está firmado.

## Servidor dedicado

```
NetBOR-Server.exe -dedicated 27015 -room "Mi sala"
```

En Linux, el programa es `./NetBOR-Server`. Escribe `/help` en su consola para ver los comandos. No envía mods: los jugadores ya deben tenerlos.

## Si algo falla

[Abre un aviso](https://github.com/NoldorRanzou/NetBOR/issues) y di qué mod era, cuántos jugaban y qué estaba pasando. Adjunta `OpenBorLog.txt` y los archivos que empiezan con `Report`, de `v3/Logs` o `v4/Logs`.

## Créditos

NetBOR es obra de Noldor Ranzou y está basado en OpenBOR, de Senile Team y el OpenBOR Team. No es un proyecto oficial de OpenBOR. Las licencias están en la carpeta `Licenses` del ZIP. Los mods pertenecen a sus autores.
