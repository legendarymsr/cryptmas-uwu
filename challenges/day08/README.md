# Day 08: Backup from an Old Laptop

**UwU UNDERGROUND // CRYPTMAS LEAK DESK**
**LEAK 08/12 · FILESYSTEM BACKUP**
*Incident UWU-XMAS-12: The Gift Vault Job*

The crew dug up a backup from an old Linux laptop before a winter reinstall.
It is a plain tar archive with a home folder inside: configs, a playlist, a
download with a strange name, a parcel with no label, and a copy of the shell
history of whoever used it.

The holiday word inside is split into three pieces of three letters. One piece
is base64, one is gzip, and one was typed into the shell. File names tell you
nothing here, so ask `file` what each thing really is. Nothing is hidden behind
a leading dot.
Use `tar`, `file`, `base64 -d` and `zcat`.

**Files:** `backup.tar`

*Difficulty: medium*
