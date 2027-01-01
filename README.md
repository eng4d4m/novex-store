# Novex Store

Games and books that Novex OS downloads from its **Store** app.

- `index.json` is the list the device reads. Each item has an `id`, a type (`g` game, `b` book), a version `v`,
  names and descriptions in English and Arabic, and its files with their size and SHA-256.
- `items/<id>/` holds the files. Games are Game Maker games (`game.txt`, `art.bin`, `mapN.bin`) and are saved
  on the card in `/games/<name>`. Books are plain text and are saved in `/books`.
- To update an item, change its files, raise its `v` and write the new sizes and SHA-256 values into `index.json`.
  The device then shows **Update**.

The books are classical Arabic texts in the public domain (texts from the OpenITI corpus, without editors' notes).

This repository must be **public**, so the device can download the files without a password.
