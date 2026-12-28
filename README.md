# NetBOR

**Play [OpenBOR](https://github.com/DCurrent/openbor) mods online with up to 4 players, on Windows and Linux.**

[**Download the latest version**](https://github.com/NoldorRanzou/NetBOR/releases/latest) · [Leer en español](README.es.md)

NetBOR adds online play to OpenBOR, the engine for beat 'em up games. Open it, choose a room and play: there is nothing to install.

## Two programs, for old and new mods

| Program | Based on | For |
|---|---|---|
| **NetBOR3** | OpenBOR 3.0 Build 6391 | Mods made for OpenBOR 3.0 |
| **NetBOR4** | OpenBOR 4.0 Build 7735 | Mods made for OpenBOR 4.0 |

If a room uses the other one, NetBOR offers to change to it and enters the room again.

## Features

**Online play**
- From 2 to 4 players, with several on the same PC if you want. Each mod sets how many can play.
- Windows and Linux players can share a room.
- The button delay adjusts itself to the connection, or you can set it by hand.
- Enter a game that has already started.
- If the connection is lost, NetBOR tries to enter again by itself.
- Watch as a spectator, and take a place when one is free.

**Rooms**
- Room list inside the game, with ping, filters and favorites.
- Rooms with a password, or hidden from the list.
- It can open the port of your router by itself (UPnP).
- Chat, and a table with the players and their ping.

**Mods**
- If you don't have the mod of the room, you can download it from the host.
- It checks that everyone has exactly the same mod.
- You can limit the download and upload speed, or stop sharing your mods.

**Order in the room**
- Votes to remove or mute a player, start again, change the mod or set the delay. The host can turn them off.
- The host can remove, mute and ban players.
- When a player wants to end the game for everyone, the host has the last word.

**And also**
- Record your games and watch them again.
- Automatic updates, which you can turn off.
- Dedicated server without a window, which updates itself when it is empty.
- Can be opened from [NukemNet](https://nukemnet.com) (Windows).

## How to start

1. Download the ZIP for your system from the [latest version](https://github.com/NoldorRanzou/NetBOR/releases/latest), and extract all of it to a normal folder.
2. Put your mods, the `.pak` files, in `v3/Paks` or `v4/Paks`. **NetBOR does not include mods.**
3. Open it:
   - **Windows:** `Play online - NetBOR3.bat` or `Play online - NetBOR4.bat`
   - **Linux:** `play-online-netbor3.sh` or `play-online-netbor4.sh`
4. Write your name, and choose a room or "Create a room".

If nobody can enter your room, open UDP port **27015** on your router. The `README.txt` in the ZIP explains the keys, the votes and everything else.

**You need** 64-bit Windows 10 or 11, or 64-bit Linux from 2018 or later with X11 or Wayland. Everyone in a room needs the same version of NetBOR.

Windows may show "Windows protected your PC", because the program is not signed.

## Dedicated server

```
NetBOR-Server.exe -dedicated 27015 -room "My room"
```

On Linux, the program is `./NetBOR-Server`. Write `/help` in its console to see the commands. It does not send mods: the players must already have them.

## If something fails

[Open an issue](https://github.com/NoldorRanzou/NetBOR/issues) and say which mod it was, how many were playing and what was happening. Attach `OpenBorLog.txt` and the files that start with `Report`, from `v3/Logs` or `v4/Logs`.

## Credits

NetBOR is made by Noldor Ranzou and based on OpenBOR, by Senile Team and the OpenBOR Team. It is not an official OpenBOR project. The licenses are in the `Licenses` folder of the ZIP. The mods belong to their authors.
