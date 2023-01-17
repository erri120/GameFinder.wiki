# Finding games installed Epic Games Store

The default path to the manifest directory is `C:\Program Data\Epic\EpicGamesLauncher\Data\Manifests` or you can look up the path using the registry by opening the key `HKEY_CURRENT_USER\Software\Epic Games\EOS` and reading the value `ModSdkMetadataDir`.

Inside the manifest directory are `*.item` files with are just JSON encoded manifests. You can deserialize these files with your favorite JSON library and extract the following values:

- `CatalogItemId`
- `DisplayName`
- `InstallLocation`
