[GOG Galaxy](https://www.gog.com/galaxy) uses the Windows registry to store all information:

![Screenshot of the Windows Registry Editor](./assets/GOG_RegistryEditor.png)

Every sub-key under the key `HKEY_LOCAL_MACHINE\Software\GOG.com\Games` is a game. The name of each sub-key is the ID of the game, but you can also extract the ID from one of the values.

Note that the Windows registry is case-insensitive, and you should be mindful of the differences between the 32-bit and 64-bit [registry views](https://learn.microsoft.com/en-us/windows/win32/winprog64/accessing-an-alternate-registry-view). **Do not** use `WOW6432Node` in the key, instead use the correct registry view and let Windows do the work.

**Other Implementations**

- [ModOrganizer2](https://github.com/ModOrganizer2/modorganizer-basic_games/blob/master/gog_utils.py)
- [Playnite](https://github.com/JosefNemec/PlayniteExtensions/tree/master/source/Libraries/GogLibrary)
- [Vortex](https://github.com/Nexus-Mods/vortex-api/issues/33)
- [HeroicGamesLauncher](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher/tree/main/src/backend/gog)
- [HeroicBashLauncher](https://github.com/redromnon/HeroicBashLauncher/blob/main/func/listinstalled.py)
