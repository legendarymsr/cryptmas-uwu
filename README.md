# 🎄 12 Days of Cryptmas: UwU Underground Edition 🎄

**UwU UNDERGROUND // CRYPTMAS LEAK DESK**
**Incident UWU-XMAS-12: The Gift Vault Job**
*Status: open. Outside cryptanalysts welcome, cuties especially.*

## The incident

At 00:01 on the first of December, someone inside the UwU Underground studio
locked the holiday gift vault and scattered the password across twelve leaks.
Yuki posted the first one before anyone else had coffee. Yuma swears the beeps
on the booth monitors are "just the mix". Yin has opened an incident ticket and
closed it again twice.

The leaks are ciphers, encodings and a couple of suspiciously broken files.
Each one hides a single holiday word.

The crew has agreed to let outside investigators take a look. That means you.

## Your job

Solve the twelve leaks in `challenges/`, one per day if you like. They start
easy and get a bit harder towards the end, but you can do them in any order.

Every answer is **one lowercase holiday-themed word with no spaces or
punctuation** (for example `holly` or `eggnog`).

## The leaks

| Day | Title | Difficulty |
|---|---|---|
| 01 | The Triple-Wrapped Leak | beginner |
| 02 | Six Shifts to the Right | beginner |
| 03 | Beeps on the Booth Monitors | beginner |
| 04 | The Memo with the Weird Font | easy |
| 05 | Star of the Show | easy |
| 06 | Yennifur's Keyword | medium |
| 07 | Yulia's Columns | medium |
| 08 | Backup from an Old Laptop | medium |
| 09 | The Present That Lied About Its Size | medium |
| 10 | The Secret Santa Hash | medium |
| 11 | A Public Key That Is Not So Public-Safe | intermediate |
| 12 | The Last Leak | intermediate |

Each folder has a short briefing (`README.md`) and the evidence itself.

## The final gift

The password to the final gift is all twelve answers joined together in day
order, with nothing between them:

```text
day01 + day02 + day03 + ... + day12
```

For example, if the answers were `holly`, `jolly`, `noel`, the password would
start `hollyjollynoel...`.

The gift is in `final-gift/final_gift.tar.gz.age`, encrypted with
[age](https://age-encryption.org) in passphrase mode. To open it:

```sh
age -d -o gift.tar.gz final-gift/final_gift.tar.gz.age
tar xzvf gift.tar.gz
```

age will ask for the passphrase. Type the twelve answers joined together.

**What is the prize?** An UwU Underground-themed Hyprland desktop (a "rice"),
packaged as a Guix Home configuration. You need Guix to apply it, but you can
unpack the gift and read every file without it. The note inside, `gift.txt`,
tells you how to try it safely first.

No age installed? Most distros have it (`apt install age`, `pacman -S age`,
`nix-shell -p age`).

## Checking your answers

There is no scoreboard. The final gift is the check: if it decrypts, all twelve
answers are right. If it does not, age will say it failed to decrypt, and one of
your words (or their order) is wrong. Answers are all lowercase; make sure no
spaces or dashes sneak in.

## Ground rules

- Everything here can be solved with standard tools: Python 3, coreutils,
  `base64`, `tar`, `file`, `sox` or Audacity for the spectrogram, a hex editor
  for the PNG. Nothing needs brute force over a big keyspace.
- Hints are built into the briefings. Read them twice.
- Have fun and stay festive.

## About the theme

This is an unofficial fan-made puzzle set, made in the style of HimugLamuh's
yearly "12 Days of Cryptmas" event and themed around UwU Underground, the
anonymous cybersecurity-satire virtual idol group. It is not made by, endorsed
by or connected to either of them. All puzzles and text here are original.

Solutions will be released later, once everyone has had a fair shot at the vault.

Merry Cryptmas! ❄️🐾
