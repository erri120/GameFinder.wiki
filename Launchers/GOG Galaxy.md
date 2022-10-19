# Finding games installed GOG Galaxy

GOG Galaxy is handled purely via the Windows registry. Open `HKEY_LOCAL_MACHINE\Software\GOG.com\Games` and iterate over the sub-keys. The name of each sub-key is the ID of the game and the sub-key contain the following values:

- `gameID`
- `gameName`
- `path`

Note that the Windows registry is case-insensitive.
