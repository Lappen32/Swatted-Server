# Changelog

The AMP template's versions. Each one raises `Meta.ConfigVersion` in `swatted.kvp`; after the merge, AMP takes it with
**Fetch** and the instance's **Update** (README, step 11).

## [13] – 2027-01-02

### Changed

- The template's repository is called `Lappen32/SwattedServer` instead of `Lappen32/Swatted-Server`. AMP 2.8 cannot update an
  instance from a repository with a hyphen in its name: it looks for the template in the folder `--main`, and the instance
  keeps its old version. In AMP, replace the entry under **Configuration Repositories**; an instance from before this
  version still takes no new ones and has to be created again once (README, step 11). GitHub forwards the old address.
- README: why the tile's **Update** failed and what to do with an older instance (step 11); what is tried in AMP by now.

## [12] – 2027-01-02

### Added

- **Serverversion** on AMP's status page (`Console.ServerInfoRegex`): the game version of the running server, read from its
  first log line. All versions in the list write that line, so no new game version is needed. The description of
  **Spielversion** says where to find it and where the newest version is listed.

### Changed

- **Plätze** is called **Maximale SWAT-Spieler**, **Terroristen-Plätze** is **Maximale Terroristen-Plätze** and
  **Einstellungen sperren** is **Ingame-Einstellungen überschreiben**. Only the names: an instance keeps its values.

## [11] – 2027-01-02

### Added

- **Geteilte Sicht** (shared view, `--shared-vision`, on by default as in the game's lobby): whether every player also sees
  what the others on their side see. From game version 0.13.0 on.
- **Jahreszeit:** **Zufällig** (`--season=zufall`). On a random map the server draws the season already with **Karte**. On the
  game's own maps it needs a game version after 0.14.1 that knows the word; an older server logs `Warnung: Unbekannte
  Jahreszeit „zufall“.` once per start and takes the map's own season.

### Changed

- The section **Einsatz** is called **Spiel overwrites**, **Gegner** is **Terroristen Anzahl** and **Stärke** is **Terroristen
  Stärke**. Only the names: an instance keeps its values.

### Removed

- **Andere Spielversion** and the choice **Swatted-Website – andere Version**: a version that is not in the list yet comes with
  **Neueste**.
- **Download-Adresse (Linux)** and **(Windows)** and the choice **Von der Download-Adresse**. Without the website,
  **Manuell hochladen** stays.
- An instance whose **Download** was on one of these two has to choose **Swatted-Website** or **Manuell hochladen** again:
  with the old choice **Update** downloads nothing.

## [10] – 2027-01-01

Choose the game version in AMP instead of uploading the server archive. Needs a free account on the Swatted website: its
server key lets AMP download the server (README, step 1).

### Added

- **Swatted-Website** under **Download** (the default for a new instance): **Update** downloads the chosen version from the
  website.
- **Spielversion:** **Neueste** (the newest), 0.14.1, 0.14.0 or 0.13.0.
- **Swatted-Website – andere Version** with **Andere Spielversion:** any version by its number. AMP takes the list only from
  the template; a version newer than the template works this way, or with **Neueste**.
- **Server-Schlüssel:** the key from your account on the website.

### Changed

- The server archives are called `Swatted-<version>-dedicated-server-linux.zip` / `-windows.zip` and hold only the server:
  they never start as the game and hold none of its sounds. Download address and upload by hand stay.
- README: the server key (step 1), the download settings (step 4), a new game version (step 10), updating an instance from
  version 9 (step 11), the download's error codes (troubleshooting).

## [9] – 2026-12-02

Terrorist players (game 0.13.0: up to 8 players on the terrorist side join a lobby on top of the SWAT players). The
template still counted 4 users and could not limit them.

### Added

- **Terroristen-Plätze** (`--max-terrorists`, 0–8, 8 by default; 0 = no terrorist players): how many players on the
  terrorist side the server takes. Needs a game version with the option (after 0.13.0, the game's branch
  `worktree-fix-mp-server`); an older server logs `Warnung: Unbekannte Option „max-terrorists“.` once per start and
  takes 8 as before.

### Changed

- `App.MaxUsers` 12 instead of 4 (4 SWAT and 8 terrorist slots): the log's join and leave lines count both sides
  (`(n/12)`), AMP's user count now matches them.
- **Plätze** names the SWAT players; the description of the template names both sides.
- README: the settings (step 4), counting players (step 6), terrorist players and the lobby leader - a SWAT player
  first, from the same game version on - (step 8), `set terrorists` (step 9).

## [8] – 2026-12-01

Several Swatted instances in AMP: each one has another port (AMP gives a further instance the next free one), and their
lobbies could not be found by a lobby code. The fix is in the game (version 0.13.0, branch
`worktree-feat-amp-port-codes`); the template only describes it - nothing changes in how AMP starts the server.

### Changed

- **Öffentliche Adresse:** the lobby code now covers the ports 47250 to 47505 - 6 characters on 47250, 47252, 47254
  and 47256 as before, 7 on the others. Up to version 7 the setting named only the four.
- The port's description: every instance needs its own; join by lobby code or `address:port`.
- README: several instances (step 5), the lobby code (step 8).

## [7] – 2026-12-01

### Added

- **Tile image:** the Swatted tile in AMP (the application list and the instance's tile) shows the Swatted banner
  (the title "SWATTED – Taktischer Top-Down-Shooter" beside a team breaching a room) as its background:
  `Meta.DisplayImageSource` points to `swatted-tile.jpg` in this repository (1500 × 500, scaled down from the 3000 ×
  1000 banner) instead of `none:`. AMP loads it from `raw.githubusercontent.com`, so it shows once this version is on
  `main`.

## [6] – 2026-11-30

### Removed

- **Maximaler RAM** (`--max-ram`): the server only watched this soft limit; what caps its memory is AMP's container
  memory limit (README, step 7). An instance updated to this version no longer passes `--max-ram`, so the server runs
  without the soft limit; `status` still shows its RAM on Linux.
- **UPnP** (`--upnp`, `{{upnp}}` in `App.CommandLineArgs`): it did not help in AMP. From the Docker container the
  request does not reach the router, and where it did, the server removed the port mapping when it stopped - with sleep
  mode on (the default) nobody from the internet could wake it. A server at home needs a port forward in the router.

### Changed

- README: the settings (step 4), a server at home (step 5), step 7 without the RAM limit.

## [5] – 2026-11-14

Best with a Swatted server build from 0.11.0 on that names its memory manager in the log (the branch
`worktree-feat-server-ram-saver` of the game on); an older build runs with jemalloc too, it only does not say so.

### Added

- **jemalloc on Linux:** AMP installs `libjemalloc2` into the container (`Meta.ExtraContainerPackages`), the start
  preloads it (`App.EnvironmentVariables`: `LD_PRELOAD`, `MALLOC_CONF` with a background thread that gives freed memory
  back after a second; `MALLOC_ARENA_MAX` 2 for glibc where jemalloc is missing). Measured with the exported build:
  the empty server 191 instead of 375 MB, a mission 353 instead of 403 MB, back in the lobby 313 instead of 403 MB.

### Changed

- README step 7: jemalloc, the measurements, how to check it, the hard limit (512 MB), why the frame rate stays;
  the troubleshooting for `Speicherverwaltung: glibc`. The setting "Maximaler RAM" names the new figures.

## [4] – 2026-11-14

### Changed

- **Sleep mode on** again, as in version 2 (`App.SupportsUniversalSleep=True`,
  `App.UniversalSleepApplicationUDPPortRef=GamePort`, `Limits.SleepMode=True`). CubeCoders switched sleep off in their
  own templates (October 2026); a template from another repository keeps its own setting. Use AMP 2.8.0.10 or newer.
- README: sleep mode again; the AMP 2.8 upgrade error ("--main") and its way round (a new instance) in step 11 and the
  troubleshooting.

### Fixed

- The reason in version 3 was wrong: sleep mode did not make AMP hang in "Stopping". The instance never got version 2:
  AMP's template upgrade failed ("Config manifest file does not exist:
  Plugins/ADSModule/DeploymentTemplates/--main/swattedconfig.json"), and the hang came with that failed upgrade.

## [3] – 2026-11-14

### Changed

- **Sleep mode off** again (`App.SupportsUniversalSleep=False`, `Limits.SleepMode=False`): AMP 2.8 has switched sleep
  mode off for all Generic-module templates for now. (A second reason given here, that sleep mode made AMP hang in
  "Stopping", was wrong - see [4].)
  The player IDs in the join / leave lines and the RAM limit stay.
- README: the sleep mode section says why; troubleshooting for "Stopping".

## [2] – 2026-11-14

Needs a Swatted server build that knows `--max-ram` (0.11.0 from the branch `feat/server-ram-sleep` on). An older
build logs "Unbekannte Option „max-ram“" and otherwise runs as before.

### Added

- **Maximaler RAM** (MB, 0 = no limit), passed as `--max-ram`: the server watches its memory against it (soft limit;
  the hard one is AMP's container memory limit).
- **Sleep mode**, on by default: with nobody playing for 5 minutes AMP stops the server and listens on its UDP port;
  the first player who joins wakes it.
- `CHANGELOG.md`.

### Changed

- The join and leave regexes read the player's ID (`, ID <id>` at the end of the server's lines), so two players of
  the same name count as two; lines without it still match.
- README: sleep mode, RAM limit, updating the template in AMP, troubleshooting; this repository is the template's only
  copy.

## [1] – 2026-11-14

- The first template: Swatted's dedicated server (`--headless -- --server`) in AMP's Generic module - settings,
  UDP port 47250, download from an address or by hand, console, the ready / join / leave lines.
