# Swatted server with AMP

These files are a template for [AMP by CubeCoders](https://cubecoders.com/AMP) (the "Generic" module). With it, the
multiplayer lobby of Swatted runs on a server of your own: nobody has to host, and no player has to open a port. The
server is the same game as the client, only without a window (`--headless -- --server`).

The game is in German, and so are the server's log, its console answers and the template's settings in AMP. This
guide quotes them as they appear, with their meaning next to them.

| File | Contents |
|---|---|
| `swatted.kvp` | program, command line, stop command `quit`, detection of "Server bereit" (ready), joins and leaves, the server's version, sleep mode, jemalloc |
| `swattedconfig.json` | the settings in AMP: Server, Spiel overwrites (the lobby's starting values), Download |
| `swattedports.json` | UDP port 47250 (a further instance gets the next free one, step 5) |
| `swattedupdates.json` | "Update": fetch the chosen game version from the Swatted website and unpack it |
| `swattedmetaconfig.json` | empty (the server has no config file) |
| `swatted-tile.jpg` | the background image of the Swatted tile in AMP: the Swatted banner (`Meta.DisplayImageSource`, loaded from GitHub) |
| `manifest.json` | identifies this template repository `Lappen32/SwattedServer` (see step 2) |
| `CHANGELOG.md` | the template's versions (`Meta.ConfigVersion`) |

**Status:** server start, console, log and a game against bots are tested locally
(`tests/dedicated_server_test` in the game's repository, also with the exported Windows build; the template last
checked against game 0.13.0, the branch `worktree-feat-amp-port-codes`: two servers on ports next to each other, a
game joining the second by its 7-character code; template version 9 against the game's branch `worktree-fix-mp-server`:
the terrorist slots, AMP's user count). On AMP 2.8 (Linux, Docker) start, console and stop work; sleep mode (on again in
template version 4) is not tried there yet. jemalloc (template version 5) is measured with the exported Linux build,
not yet in AMP's container. Game version 0.14.0 (not released yet; its state of 2026-12-22, commit `0846ec2`) is checked
with template version 9: the test above, the exported Linux build with the template's start line and two servers
on the ports 47250 and 47251; not in AMP and not on Windows. Template version 10 (choosing the game version): its download
stages are run against a local copy of the website with the real server archives of 0.13.0, 0.14.0, 0.14.1 and a
build of 0.15.0, each started with the template's start line; on AMP 2.8 the download and start of 0.14.1 work. Template
version 11 (shared view, random season): the start line against game 0.14.0, where only `season=zufall` is unknown
(step 4). Template version 12 (the server's version on the status page): the regex against the start line of 0.13.0,
0.14.0 and 0.14.1, and on AMP 2.8 with 0.14.1. Template version 13 (the repository's new name): on AMP 2.8.0.12 a copy of
the template in a repository without a hyphen took a new version with the tile's **Update** (step 11).

## 1. Get a server key

AMP downloads the server from the Swatted website, in the game version you choose. The website gives the server to
everyone with an account there, so AMP needs a key of yours:

1. Sign up (free) or sign in at [swatted.lp32.de](https://swatted.lp32.de/konto.php).
2. In your account, under **Eigener Server** (dedicated server), click **Schlüssel erzeugen** (create key) and copy the
   key. It is shown only this once; a new one replaces it.

The key belongs to your account: do not pass it on or show it in a screenshot. Everyone who runs a server gets their own.
One key works for all your instances.

The server is a program of its own: it never starts as the game and holds none of the game's sounds.

**Linux from game version 0.14.0 on:** the server needs glibc 2.34 or newer (Debian 12, Ubuntu 22.04). That matters
above all for AMP without Docker, where it is the host's glibc.

## 2. Add the template to AMP

AMP loads templates from GitHub repositories, such as this one. It holds only the template files, nothing of the
game. AMP has no field for credentials there, so this repository must stay **public**.

1. In AMP (the ADS instance): **Configuration → Instance Deployment → Configuration Repositories**, add
   `Lappen32/SwattedServer:main`.
2. Click **Fetch**, then reload the page in your browser.

**The repository's name must not contain a hyphen.** AMP 2.8 cannot update an instance from a template repository with a
hyphen in its name (step 11). That is why this one is no longer called `Swatted-Server`; GitHub forwards the old address.

**Changing the template:** this repository is the template's only copy (the game's repository no longer holds one).
The game's `tests/dedicated_server_test` checks a checkout of it against the server:
`godot --headless --path . res://tests/dedicated_server_test.tscn -- --amp=<path to this checkout>`. A change raises
`Meta.ConfigVersion` in `swatted.kvp` and gets a section in `CHANGELOG.md`; after the merge, update AMP (step 11).
For a new game version, add a line to `GameVersion`'s `EnumValues` in `swattedconfig.json` (below `latest`).

## 3. Create the instance

**Create Instance** → choose **Swatted** as the application → set **After Creation** to **Do Nothing** → create and open
it. Then enter the server key (step 4, **Download**) before the first **Update**.

With a choice that updates at once, such as **Update and Start Always**, AMP starts the download before you can enter the
key: it fails with `403 (Forbidden)` and the instance shows "Unable to run". You need no new instance then: enter the key
and click **Update** again.

## 4. Settings

Under **Configuration → Swatted**:

**Server**

| Setting | Meaning |
|---|---|
| Servername | the server's name, shown at the top of the lobby |
| Passwort | the password to join; empty = none |
| Maximale SWAT-Spieler | SWAT player slots (2–4); the terrorist players have slots of their own (next row) |
| Maximale Terroristen-Plätze | terrorist player slots (0–8, 0 = none): players on the game's terrorist side, on top of the SWAT players, each one replacing 3 bots. Needs a game version with the option (after 0.13.0); an older server logs `Warnung: Unbekannte Option „max-terrorists“.` and takes 8 |
| Öffentliche Adresse | optional, the public IPv4: the log then also shows a lobby code (step 8) |
| Ingame-Einstellungen überschreiben | override the in-game settings: on = only the server sets map and mission; off = the lobby leader picks them in the game |
| Zurück zur Lobby nach | seconds after a mission until everyone is back in the lobby, unless the leader chooses first (0 = never) |

How much memory the server may use is set by AMP's container memory limit, not here (step 7).

**Spiel overwrites**: the lobby's starting values

| Setting | Meaning |
|---|---|
| Karte | the map: `practice` or `random` |
| Einsatz | the mode: Jagd (hunt), Bombe (bomb), Geiseln (hostages) |
| Terroristen Anzahl | how many terrorists (the console's `enemies`) |
| Terroristen Stärke | how well they fight (the console's `skill`) |
| Tageszeit | day, night or random |
| Jahreszeit | the season: **Karte** = the map's own (a random map draws one), a fixed one, or **Zufällig** (random). On the game's own maps **Zufällig** needs a game version after 0.14.1; an older server logs `Warnung: Unbekannte Jahreszeit „zufall“.` and takes the map's own |
| Friendly Fire | whether players can hit each other |
| Geteilte Sicht | shared view: on = every player also sees what the others on their side see; off = only what they see themselves. From game version 0.13.0 on |

**Download**

| Setting | Meaning |
|---|---|
| Download | where **Update** gets the server from: **Swatted-Website** (the default) or **Manuell hochladen** (by hand, see below) |
| Spielversion | the game version: **Neueste** (the newest) or one from the list (0.14.1, 0.14.0, 0.13.0) |
| Server-Schlüssel | your key from step 1 |

Choose the version, enter the key, save, then click **Update**: AMP downloads that version and unpacks it. The players
need the same version. It works for older versions too, and for going back to one.

Without the website, **Manuell hochladen** (upload by hand): in the **File Manager**, open the folder `swatted`, upload the
server archive, unpack it (right-click → Extract) and delete the archive. Then click **Update** once: on Linux this makes the
program executable.

Signed in, the website offers the newest version's archives for this (`Swatted-<version>-dedicated-server-linux.zip` and
`-windows.zip`, the files at the top level). From game version 0.14.0 on, each also holds the game's native library
(`libswatted_native…`, `.so` or `.dll`): it has to stay beside the program.

## 5. Start

Click **Start**. The console shows `Server bereit: …` (server ready), and AMP then shows the server as running. AMP
counts the players who join or leave.

The port is **UDP 47250**. AMP shows it under **Network** and can change it. This UDP port must be open in the
server's firewall (and, for a server at home, in the router).

**Several instances:** each Swatted instance needs a port of its own. AMP gives every further instance the next free
port (47251, 47252, ...); the line `Server bereit` in its console names it. From game version 0.13.0 on, servers on
ports next to each other do not get in each other's way, and every port from 47250 to 47505 has a lobby code (step 8).
An older server build may not start on the port right after another instance's (its LAN search held that port):
update the server archive, or give the instances every second port (47250, 47252, ...).

The game has no list of servers: players join each instance by its own lobby code or `address:port` (step 8). A join
by code first asks the local network for the server, on the game port + 256 (47506 for 47250). The template opens only
the game port, so from AMP's Docker container that question may not reach the server (not tried): a player in the
server's own network then joins with its local `address:port`.

**A server at home:** forward the UDP port in the router yourself. The template does not ask the router by UPnP (it
did up to template version 5): from AMP's Docker container the request does not reach the router, and where it did,
the server took the port back when it stopped - so while it sleeps (step 6) nobody from the internet could wake it.

## 6. Sleep mode

The template supports AMP's sleep mode, and it is **on** by default: once AMP has counted no player for 5 minutes, it
stops the server and listens on its UDP port itself. While the server sleeps it uses no CPU and no RAM.

* **AMP version:** use AMP 2.8.0.10 or newer, which fixed sleep bugs of the earlier 2.8 builds. CubeCoders have switched
  sleep mode off in their own templates for now (October 2026) while they test the reworked sleep; this template comes
  from a repository of its own and keeps it. Should it misbehave, switch it off in the instance (see "Settings" below).
* **Waking up:** the first player who joins wakes it. AMP starts the server, which takes a few seconds; the game keeps
  trying for up to 20 seconds and shows "Verbinde … Ein Server im Ruhezustand braucht ein paar Sekunden." (connecting -
  a sleeping server needs a few seconds), then the player is in the lobby. A game version without this retry gives up
  after 8 seconds: join again once the console shows `Server bereit`.
* **Back to sleep:** woken, but nobody joined within 2 minutes (the doze delay), the server sleeps again. Should a stray
  packet on the port (a port scan) wake it, the doze delay puts it back to sleep.
* **Counting players:** AMP shows up to 12 users (template version 9: 4 SWAT and 8 terrorist slots; up to version 8 it
  said 4). It counts them by the log lines `Beigetreten: <name> (n/max), ID <id>` (joined) and
  `Verlassen: <name> (n/max), ID <id>` (left). The ID keeps two players of the same name apart. A server build from
  before the ID logs the lines without it; the template still reads them, by name.
* **Why a player left:** from game version 0.12.0 on, the line after each `Verlassen` line says why:
  `Grund: selbst verlassen` (left on purpose), `Grund: Spiel beendet` (closed the game), `Grund: Verbindung verloren`
  (connection lost) or `Grund: entfernt` (removed by the leader or the `kick` command). It is a line of its own, so the
  leave line keeps its form: no regex of the template reads it, and the template needs no new version for it. In a
  running mission the players see the same in the top right corner of their screens.
* **Settings:** switching sleep off, the delays and "sleep on start" are AMP's own settings of the instance (its sleep
  mode section). With sleep off the server keeps running; an empty lobby costs little CPU but its RAM (about 300 MB
  with jemalloc and game version 0.14.0, step 7).

## 7. RAM and jemalloc

The template has no RAM setting (up to version 5 it had **Maximaler RAM**, a soft limit the server only watched). The
limit that counts is AMP's container memory limit (see "Hard limit" below).

* On Linux the console's `status` shows the server's memory (its resident memory): `RAM 350 MB`.
* At the start the log names the memory manager: `Speicherverwaltung: jemalloc (gibt freien Speicher ans System
  zurück).` (jemalloc, gives free memory back to the system).
* The server paints no floor or wall textures (nobody sees them): that saves about 50 - 70 MB in a mission.

**jemalloc** (template version 5): on Linux the server runs with the memory manager jemalloc. AMP installs the
package `libjemalloc2` into the instance's Docker container (`Meta.ExtraContainerPackages`), and the start preloads it
(`LD_PRELOAD`, set in `App.EnvironmentVariables` with its settings in `MALLOC_CONF`). Linux's default memory manager
(glibc) keeps memory the game has freed: the empty server stays at the peak it reached while loading the game's
scripts, and after a mission at that mission's peak. jemalloc gives it back within about a second. Measured with the
exported Linux build (game **0.11.0**, the practice map, enemies "Viele"; game 0.14.0 needs more, below):

| | glibc | jemalloc |
|---|---|---|
| empty server | 375 MB | 191 MB |
| mission | 403 MB | 353 MB |
| back in the lobby | 403 MB | 313 MB |
| largest random map, three missions | up to 444 MB | up to 378 MB (430 for a moment while the level is built) |

* **Check:** the log line `Speicherverwaltung: jemalloc`. It reads `glibc` when jemalloc did not load.
* **Without Docker** (AMP directly on a Linux host): install it there (`apt install libjemalloc2`). Without it the
  console shows `ERROR: ld.so: object 'libjemalloc.so.2' from LD_PRELOAD cannot be preloaded (cannot open shared
  object file): ignored.` once per start, and the server runs with glibc as before.
* **Windows:** does not apply (Windows' own heap; the variables are ignored).

**Game version 0.14.0** needs much more. Measured with its exported Linux build (state of 2026-12-22) with jemalloc,
one player, enemies "Viele", not in AMP's container:

| resident memory of the server | 0.14.0 |
|---|---|
| empty server | 299 MB |
| practice map, mission | up to 517 MB |
| largest random map (size "Riesig"), mission, three runs | up to 631–660 MB |

A container's limit also counts cached files, such as the program itself: on the largest map it counted up to
689–713 MB.

**Hard limit:** run the instance in a Docker container and set AMP's container memory limit (edit the instance in
AMP's instance list): at that limit the system ends the server. From game version 0.14.0 on set **1024 MB**. **512 MB
is not enough** any more: on the largest random map with that limit, one mission ended with the system killing the
server, in a second one the server stopped answering. The sleep mode frees all of it while nobody plays.

**Frame rate:** the server's 60 frames a second are fixed. A lower rate would save CPU, not memory - what the server
holds depends on the level and its objects, not on how often it updates them - and the players' games run their bots'
puppets at the same rate.

## 8. Playing

In the game: **Multiplayer → Beitreten** (join), enter the server's lobby code or its `address:port` (e.g.
`203.0.113.7:47250` or `swat.example.com:47250`) and the password. The server's name is shown at the top of the lobby.

* **Lobby code:** with **Öffentliche Adresse** set, the console's line `Beitreten: Code ... oder ...` (join: code ... or
  ...) gives it after the start. On the ports 47250, 47252, 47254 and 47256 it has 6 characters, on the other ports up
  to 47505 7 characters (from game version 0.13.0 on; older games know only the 6-character ones). Upper and lower case
  count. Any other port has no code: join with `address:port`.

* **Terrorist players:** from game version 0.13.0 on, players on the game's terrorist side join with the same code or
  address, up to **Maximale Terroristen-Plätze** of them (the log counts both sides: `(n/max)`, max = Maximale
  SWAT-Spieler + Maximale Terroristen-Plätze).
  A lobby with no SWAT player in it does not start. A full side refuses with "Kein Platz mehr für Terroristen (n
  Spieler)." (no slot left for terrorists), a server with 0 slots with "Dieser Server nimmt keine Terroristen-Spieler
  auf." (this server takes no terrorist players).
* **Lobby leader:** the SWAT player who has been in the lobby the longest is the lobby leader (marked "Leiter" in the
  list); a terrorist leads only while no SWAT player is in (in game versions up to 0.13.0: whoever has been in the
  longest). The leader picks map and mission, can remove players, and after a mission chooses between restart, next map
  and lobby.
* **Start:** once more than half of the players are ready, the mission starts after the countdown.
* **Version:** the server and the players need **the same game version**; otherwise the server refuses with "Andere
  Spielversion" (different game version).

## 9. Console

The commands work in English and in German; the answers are German.

| Command | Effect |
|---|---|
| `help` | all commands |
| `status` | state, frame rate, RAM, settings, players |
| `players` | players with slot, leader, ready |
| `maps` | playable maps (the IDs for `set map`) |
| `set <option> <value>` | e.g. `set enemies many`, `set map random`, `set mode hostages`, `set ff off`, `set max-players 3`, `set terrorists 2` |
| `start` | start the mission now |
| `restart` / `next` | restart the mission / next map |
| `lobby` | end the running mission, everyone back to the lobby |
| `kick <slot\|name>` | remove a player |
| `password <text\|->` | set the password; `-` removes it |
| `lock on\|off` | on = only the server changes the settings |
| `quit` | stop the server; the players see "Der Server wurde beendet." (the server was shut down). AMP's Stop does the same. |

Options for `set`: `map`, `mode` (hunt / bomb / hostages), `enemies` (none / few / normal / many), `skill` (easy /
normal / hard), `time` (day / night / random), `season` (map / spring / summer / autumn / winter), `ff` (on / off),
`max-players` (2–4), `terrorists` (0–8, the terrorist slots: they count for whoever joins next, those in the lobby
stay; game version after 0.13.0), and for random maps `size`, `indoor`, `traps` (a step from 0, as on the game's
sliders).

## 10. New game version

**Which version runs:** once the server has started, AMP's status page shows it as **Serverversion** (AMP 2.6.0.8 or newer;
the template reads it from the log line `Swatted <version> – dedizierter Server startet.`). The console's `status` names it
too. The newest version is on [swatted.lp32.de](https://swatted.lp32.de); AMP does not compare the two. The settings cannot
show it: AMP's settings hold only what you enter.

To update:

1. Under **Download**, choose the version. With **Neueste** there is nothing to change.
2. Stop the server and click **Update**.
3. Start the server.

The players need the same game version as the server.

AMP reads the list of versions from this template, so a new one appears in it only with a new template version (step 11).
You need not wait for that: **Neueste** always takes the newest.

## 11. New template version

When this repository changed (see `CHANGELOG.md`):

1. In AMP (the ADS instance): **Configuration → Instance Deployment → Configuration Repositories → Fetch**.
2. In the instance list, click the **Update** button on the Swatted instance's tile (older AMP versions: right-click
   the instance → **Refresh Configuration**). Only this takes the new template; "Update" inside the instance does not.
3. Open the instance, check the new settings, and restart the server.

**Check:** the instance's log (its `AMP_Logs`) names the version after the start: `Generic Module template config version: 13`.

**An instance from before template version 13** comes from this repository's old name, `Swatted-Server`, and does not take
new versions: AMP 2.8 (seen up to 2.8.0.12) cannot read a repository name with a hyphen and looks for the template in the
folder `--main`. The first **Update** on the tile then fails: ADS's log says `Template refresh after upgrade failed …
Origin Name: --main/swatted.kvp`, or the notification `Config manifest file does not exist: …/--main/swattedconfig.json`.
Every further one restarts the instance without an error and without the new template. First replace the entry
`Lappen32/Swatted-Server:main` in the **Configuration Repositories** by `Lappen32/SwattedServer:main` and click **Fetch**.
Then either

* **create a new instance**, which gets the current template: stop the old instance from ADS, create a new Swatted instance
  (step 3), enter the settings and the port again, click **Update** in the instance (step 4), start it, then delete the old
  one; or
* **point the instance to the new name** (not tried yet): stop it from ADS, open its `GenericModule.kvp` in ADS's **File
  Manager**, set `Meta.OriginalSource=Lappen32-SwattedServer-main`, save and start it. Then click **Update** on the tile. The
  file also holds the server key: do not pass it on.

**From template version 10 or older:** the instance keeps its old **Download** choice. If that was a download address or
**Swatted-Website – andere Version** (both gone since version 11), or the instance comes from version 9 or older, set it to
**Swatted-Website**, enter the server key and choose the version.

## Troubleshooting

* **"Keine Verbindung zum Host"** (no connection to the host) when joining: the UDP port is not open (firewall,
  router), or the address or port is wrong. AMP shows the port under Network, the console in the line `Server bereit`.
* **AMP stays at "Starting":** look at the console. "kein freier UDP-Port" (no free UDP port) means the port is taken.
  If the program is missing, Update got no archive (next point).
* **Update fails at "… von der Swatted-Website herunterladen":** the error code says why. `403`: the server key is missing,
  wrong, replaced by a newer one or its account is locked (step 1). `404`: that version does not exist or has no server
  archive (the oldest in the list is 0.13.0).
  `429`: too many tries with a wrong key, wait an hour. `502` / `503`: the website or GitHub does not answer, try later.
* **Linux: "Permission denied":** click **Update** once; it sets the execute permission.
* **Linux: the server does not start, the error names `GLIBC_2.34`:** the system is too old for game version 0.14.0 or
  newer (step 1): use Debian 12, Ubuntu 22.04 or newer, or run the instance in AMP's Docker container.
* **The log says `Speicherverwaltung: glibc`:** jemalloc did not load (step 7). In Docker: update the instance to
  template version 5 (step 11) and restart it, so AMP installs `libjemalloc2`; without Docker install it on the host.
* **AMP stays at "Stopping":** the console shows `Server wird beendet.` but AMP does not finish. On AMP 2.8 this
  came with a template upgrade that had failed (step 11, the "--main" error): stop or restart the whole instance from
  ADS, and if the error comes again, use a new instance.
* **The first join after a while fails:** the server was asleep. Join again after a few seconds, or update the game:
  newer versions wait for the server to wake up.
* **The server sleeps while someone plays:** AMP counted nobody. Check that the console shows the `Beigetreten` lines;
  with a server build from before the player ID, two players of the same name count as one - update the server.
