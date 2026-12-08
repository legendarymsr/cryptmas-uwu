# The Final Gift

**UwU UNDERGROUND // CRYPTMAS LEAK DESK**
**VAULT UWU-XMAS-12**

This is the gift vault. It is locked with
[age](https://age-encryption.org) in passphrase mode.

The passphrase is the twelve answers from `challenges/day01` to
`challenges/day12`, joined together in day order, all lowercase, with nothing
between them.

```sh
age -d -o gift.tar.gz final_gift.tar.gz.age
tar xzvf gift.tar.gz
```

Inside you will find `gift.txt` and a folder called `uwu-rice/`. Read
`gift.txt` first. The prize is an UwU Underground-themed Hyprland desktop,
packaged as a Guix Home configuration (`uwu-rice/uwu-rice.scm`). The notes at
the top of that file explain how to try it safely before applying it.
The quickest way to try the rice from a TTY, without installing anything into
your home, is `./try-uwu` inside `uwu-rice/`. The rice keeps all of its configs
in `~/.config/uwu-rice`, so it leaves your own app configs alone.

Merry Cryptmas! ❄️
