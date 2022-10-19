# Finding games installed with Origin

Origin creates manifest files in `C:\Program Data\Origin\LocalContent`. You can enumerate this folder, and it's subfolder and search for `*.mfst` files. These files contain an HTTP query string:

```
?id=Origin.OFR.50.0001456&dipInstallPath=C%3a%5cGames%5cTitanfall2
```

You can parse this query string and look for the following values:

- `id`
- `dipInstallPath`

If you use a key-value collection make sure that key lookup is case-insensitive and allows for duplicate keys. For whatever reason, some Origin manifests contain a `dipInstallPath` **and** `dipinstallpath` value.

Some manifests will have no install path, these are likely DLCs or Addons. Some manifests will also have an ID that ends with `@steam`, these games have been installed through Steam but still launch Origin.
