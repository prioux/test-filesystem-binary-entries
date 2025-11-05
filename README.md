# Test of binary filesystem entries

This repo contains:

1. 253 single-byte filenames (all bytes except 0x00 (NULL), 0x2e (.) and 0x2f (/).
2. 254 single-byte foldernames (all bytes except 0x00 (NULL) and 0x2f (/). The . folder is implicit.

The folders each contain a sinple text file names after the byte value in decimal, containing
the byte value in decimal too (e.g. `t/116` contains "116\n").

Pierre Rioux, Nov 2025
