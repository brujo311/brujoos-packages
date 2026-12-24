# BrujoOS packages

Programs, games, fonts and firmware for BrujoOS, the OS of the MINICOM 5 and MINICOM 6.
On a MINICOM with Wi-Fi:

```
merge -i plat       install a package (with its config files, man page, data) and what it needs
merge -f wui-1.1.1  install that version, also an older one kept here
merge -r plat       remove it
merge -q            installed packages
merge -l / -ld      the packages for this MINICOM (-ld: with what they are)
merge -s ed* / -sd  search names and descriptions (-sd: with details)
update              BrujoOS, the ESP32 firmware and every installed package, if newer here
```

`merge` and `update` take the newest version that runs on the board and the BrujoOS (its wish
API). BrujoOS 2.2 used `merge <pkg>`, `-R`, `-Q`, `-L`: they still work.

Everything is downloaded over HTTPS without a login, so this repository is public.

## Layout

| Where | What |
|---|---|
| `index.txt` | every package: name, version, CRC-32 of its `.pkg`, api, boards, depends, description |
| `pkg/<name>.pkg` | the current description of each package |
| `pkg/<name>-<version>.pkg` | an older major version kept (see Versions) |
| Releases | one per package version, tagged `<name>-<version>`; its assets are the package's files |

The MINICOM reads `https://raw.githubusercontent.com/brujo311/brujoos-packages/main/index.txt`
and `pkg/<name>.pkg`, then downloads each file from
`https://github.com/brujo311/brujoos-packages/releases/download/<name>-<version>/<asset>`.

## index.txt

```
# name  version  crc32-of-pkg  api  boards  depends  description
code             1.1.1      0f3c22a1 14  any        filedlg  the programmer's editor ...
wui              2.0.0      7a01c3d4 15  h723       filedlg  the MINICOM GUI ...
#+ wui           1.1.1      597b6ae3 13  any        filedlg  the MINICOM GUI ...
```

Boards and depends are comma separated (`-` = none). The description is the rest of the line.
BrujoOS 2.2 reads only the first three words of a line and skips `#` lines, so this index works
for it too.

## Versions

A new version of the same major (1.1.0 -> 1.1.1) replaces the old one. A new major (1.x -> 2.0.0)
keeps the newest of the old major: its description moves to `pkg/<name>-<version>.pkg`, its release
stays, and `index.txt` lists it on a `#+` line. A MINICOM that can't run 2.0.0 (its board, or an
older BrujoOS) gets 1.1.1 from `merge -i` and `update`; `merge -f wui-1.1.1` goes back to it on
purpose and holds it there (`update` stays on 1.x until `merge -i wui`). A fix for the older major
(1.1.2) replaces 1.1.1.

## \<name\>.pkg

`key = value` lines, `#` starts a comment (the same rules as BrujoOS `.cnf` files).

| Key | Meaning |
|---|---|
| `name`, `version`, `desc` | the package; versions compare number by number (`1.10.0` > `1.9.2`) |
| `api` | lowest wish API it needs (`MINICOM_API_VERSION`) |
| `boards` | `any`, or MCUs it runs on: `f103 f411 h723` |
| `ram` | RAM it needs to run, in bytes (`8K` allowed) |
| `depends` | other packages it needs, space separated: merge and update install them too |
| `dir` | a folder to make if missing (one per line) |
| `alias` | `<name> <command line>`: typing the name runs the command (BrujoOS 2.6; older ones ignore it) |
| `file` | `<asset> <destination> <crc32 hex> <size>`: replaced on every install |
| `config` | same, but a copy changed on the MINICOM is kept: the new one is saved as `<destination>.new` |

```
name    = plat
version = 1.0.0
desc    = platform game engine, with the demo game
api     = 10
boards  = any
dir     = /games/demo
file    = 01_plat.bin   /bin/plat.bin             5a1c33e0 11900
config  = 02_game.cnf   /games/demo/game.cnf      77e01b2c 458
```

## Games

A game for `plat`, `plat3d` or `jet` has no program of its own, only files that one of them opens. Its package names
what plays it in `depends` (installed first if it isn't there) and how to start it in `alias`:

```
name    = ruan-bros
depends = plat
dir     = /games/ruan
alias   = ruan-bros run plat ruan
config  = 01_game.cnf    /games/ruan/game.cnf    2bb64cf6 458
file    = 02_tiles.dat   /games/ruan/tiles.dat   3438169f 38743
```

`merge -i ruan-bros`, then `ruan-bros` plays it. `merge -r ruan-bros` deletes the game, its folder (unless a save or a
changed config is in it) and the alias; `plat` stays. `merge -s plat`, `merge -s jet` list the games.

## On the MINICOM

| File | What |
|---|---|
| `/conf/pkg.cnf` | `repo = https://github.com/brujo311/brujoos-packages` (change it to use a fork) |
| `/conf/pkg/installed.lst` | installed packages: `name version [hold]` (hold: stays on that major) |
| `/conf/pkg/<name>.files` | each installed file with its CRC-32, and the aliases, for `merge -r` and to see whether a config was changed |

## Making a package

Packages are built from the BrujoOS tree with `tools/mkpkg.py`, from a `package` recipe next to the
program's source. It computes the CRCs and sizes, writes `pkg/<name>.pkg`, updates `index.txt` and
creates the release with the files.
