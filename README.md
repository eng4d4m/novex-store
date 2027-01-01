# Novex Store

Games and books that Novex OS downloads from its **Store** app.

- `index.txt` is the list the device reads (one item per line, fields split by tabs; files as `path,name,size,sha256` split by `|`). `index.json` holds the same list for people to read. Each item has an `id`, a type (`g` game, `b` book), a version `v`,
  names and descriptions in English and Arabic, and its files with their size and SHA-256.
- `items/<id>/` holds the files. Games are Game Maker games (`game.txt`, `art.bin`, `mapN.bin`) and are saved
  on the card in `/games/<name>`. Books are plain text and are saved in `/books`.
- To update an item, change its files, raise its `v` and write the new sizes and SHA-256 values into `index.json`.
  The device then shows **Update**.


This repository must be **public**, so the device can download the files without a password.
