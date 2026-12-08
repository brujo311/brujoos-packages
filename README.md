# BrujoOS packages

Programs, games, fonts and firmware for BrujoOS, the OS of the MINICOM 5 and MINICOM 6.
On a MINICOM with Wi-Fi:

```
merge plat          install a package (with its config files, man page, data)
merge -R plat       remove it
update              BrujoOS, the ESP32 firmware and every installed package, if newer here
```

Everything is downloaded over HTTPS without a login, so this repository is public.

## Layout

| Where | What |
|---|---|
| `index.txt` | every package: name, version, CRC-32 of its `.pkg` |
| `pkg/<name>.pkg` | the current description of each package |
| Releases | one per package version, tagged `<name>-<version>`; its assets are the package's files |

The MINICOM reads `https://raw.githubusercontent.com/brujo311/brujoos-packages/main/index.txt`
and `pkg/<name>.pkg`, then downloads each file from
`https://github.com/brujo311/brujoos-packages/releases/download/<name>-<version>/<asset>`.

## index.txt

```
# name     version   crc32 of pkg/<name>.pkg
plat       1.0.0     5a1c33e0
```

## \<name\>.pkg

`key = value` lines, `#` starts a comment (the same rules as BrujoOS `.cnf` files).

| Key | Meaning |
|---|---|
| `name`, `version`, `desc` | the package; versions compare number by number (`1.10.0` > `1.9.2`) |
| `api` | lowest wish API it needs (`MINICOM_API_VERSION`) |
| `boards` | `any`, or MCUs it runs on: `f103 f411 h723` |
| `ram` | RAM it needs to run, in bytes (`8K` allowed) |
| `depends` | other packages it needs, space separated |
| `dir` | a folder to make if missing (one per line) |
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

## On the MINICOM

| File | What |
|---|---|
| `/conf/pkg.cnf` | `repo = https://github.com/brujo311/brujoos-packages` (change it to use a fork) |
| `/conf/pkg/installed.lst` | installed packages: `name version` |
| `/conf/pkg/<name>.files` | each installed file with its CRC-32, for `merge -R` and to see whether a config was changed |

## Making a package

Packages are built from the BrujoOS tree with `tools/mkpkg.py`, from a `package` recipe next to the
program's source. It computes the CRCs and sizes, writes `pkg/<name>.pkg`, updates `index.txt` and
creates the release with the files.
