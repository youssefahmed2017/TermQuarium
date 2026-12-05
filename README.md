# 🐠 TermQuarium

A cozy aquarium simulator that runs entirely in your terminal, built with [cozy_tui](https://github.com/youssefahmed2017/cozy_tui). Every fish is its own independently-moving widget, decorations are real ASCII art, and the whole tank keeps living (day/night, hunger, friendships, sleep) whether you're clicking around or just watching.

The game's site is [termquarium.vercel.app](https://termquarium.vercel.app) — download, docs, and the changelog. Source is this repository: [`aquarium.py`](aquarium.py) and the [`termquarium`](termquarium) package live at the repo root.

```
  Money: $141   Food: 15   Fish: 6   🌙 Night, 21°C

  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                                                  😴
        😴     😴                                 <o 😴
        o>    <o                                      o>
                                                                /^\ /^\
      )                                                        | | | |
     (            ___                                         _|_|_|_|_
      )   ~~~~~~ /   \                                        |       |
     ==   \____/ \___/                                        |_______|
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

## Install and run

Python 3.10 or newer. From a clone of this repo:

```bash
git clone https://github.com/youssefahmed2017/TermQuarium.git
cd TermQuarium
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install cozy-tui RestrictedPython
python aquarium.py
```

`cozy-tui` is the terminal UI library (PyPI package `cozy-tui`). `RestrictedPython` is required to start the game: the Cheat Console compiles every typed line with it, and that import happens when `aquarium.py` loads. The same launch works through the library's runner:

```bash
cozy-tui run aquarium.py
```

Sound is optional. `python -m pip install miniaudio` plays ambience and sound effects when the machine has an audio device. Missing either one, the game stays silent and keeps running.

`python update.py` is the dev-checkout launcher: it starts `aquarium.py` with the same interpreter. `python update.py --skip` starts the game and skips the update check.

On Windows you can skip the source install and use the installer from the site, or the latest [TermQuarium-Setup.exe](https://github.com/youssefahmed2017/TermQuarium/releases/latest/download/TermQuarium-Setup.exe).

The four ambience loops already live in `sounds/ambience/`. Regenerating them is a separate step and needs NumPy:

```bash
python -m pip install numpy
python sounds/gen_ambience.py sounds/ambience
```

## Controls

| Key                        | Action                                                                     |
|----------------------------|----------------------------------------------------------------------------|
| Click open water           | Drop a pinch of food                                                       |
| Click a fish or decoration | Inspect it                                                                 |
| `S`                        | Open the Shop                                                              |
| `G`                        | Settings                                                                   |
| `P`                        | Save                                                                       |
| `L`                        | Load                                                                       |
| `H`                        | Help                                                                       |
| `Esc`                      | Pause                                                                      |
| `Ctrl+C`                   | Return to the Main Menu (Resume, New Aquarium, Load, Settings, Help, Quit) |
| `Z`                        | Stress test — mass-spawn fish up to the cap (debug)                        |
| `` ` ``                    | Cheat Console — typed commands for testing (debug)                         |

## What's in the tank

- **Fish** — Goldfish, Angelfish, Betta, and the Shark (a predator that hunts other fish instead of food). Each one gets a personality — Friendly, Explorer, Shy, Greedy, Lazy, or Playful — that shapes its steering, and can independently also be **Sleepy**. A Sleepy fish genuinely stays asleep past the normal Night → Morning transition until a same-container Friend or Neutral tankmate wakes it (a Rival never bothers) — each attempt has a real chance to resist, but it's never permanently stuck: a randomized number of chances (fewer for a Friend than a Neutral acquaintance) guarantees it eventually wakes. Fish grow from Baby → Juvenile → Adult, get hungry, and can be sold from their Inspector panel.
- **Axolotl** — a fifth, non-predator resident, not just another fish reskinned: it rests far more than anything else in the tank (with its own closed-eyes look while doing it) and never schools, even with another Axolotl. Same price range, same growth, same everything else — the difference is personality, not power. It has its own favorite foods (Brine Shrimp, Bloodworms, Worms), which is where Treats come in.
- **Treats** — beyond bulk Fish Food (dropped in the water, eaten by whoever's nearest), the Shop also sells five named treats — Brine Shrimp, Worms, Bloodworms, Plankton, and Pizza — bought in packs and fed directly to one chosen fish from its own Inspector. Feeding a fish its favorite food (shown right there in the Inspector) earns a nicer toast, never a bigger stat — Pizza, meanwhile, is a single-serving indulgence every fish loves for no particular reason.
- **Decorations** — Plant, Driftwood, Rock, and Castle. Buying one from the Shop doesn't drop it at a random spot anymore: it hands you a ghost that follows your mouse along the tank floor until you click to place it (Esc cancels and refunds). Rock and Castle are *containers*: fish can claim one to sleep inside overnight (priority: favorite spot → a bonded tankmate's container → nearest one with room → the floor), disappearing from view until they wake. Click one to peek in, or click **Enter** for a quieter, dedicated interior view — beds, pillows, who's asleep versus lingering awake, and (if a Sleepy fish is being woken) a live *boop* — that keeps updating while it's open instead of a one-time snapshot. The whole room leaves together once everyone inside is awake, not one at a time.
- **Relationships** — every pair of fish quietly tracks a continuous bond score, nudged by real events (waking a friend up, sleeping together, giving up a home so someone else could have it) and slowly decaying if left alone. You never see the number — just a state (Rival/Dislikes/Neutral/Friend/Best Friend) and a short list of why, in each fish's Inspector. Bonds are earned, not rolled at birth.
- **Day/night cycle** — Morning, Afternoon, Evening, and Night, all read off one continuous water-temperature/tint curve: warmest in the Morning (30°C), coolest at Night (21°C), cooling steadily rather than peaking at midday. Night puts non-hungry fish to sleep (a hard stop, not just slower); genuinely cold water (🥶) slows fish down, and genuinely hot water (🥵) stresses them into losing hunger faster. As the water cools into Evening, fish increasingly (never all at once — the chance itself scales with how cold it's actually gotten) head over to a Warm Lamp if you've placed one — basking visibly nearby, any number at once — or else a nearby Rock or Castle to actually go inside and warm up, tucked away out of sight like a real overnight sleeper. 🥶 on the way, ☺️ once settled. Mornings occasionally get a lighthearted vignette when a Friend pair wakes up together.
- **Economy** — a Shop for more fish/food/decorations, visitor donations that pay out (and toast) the moment they happen rather than waiting for the day to end, an Emergency Aquarium Welfare safety net for a totally bankrupt tank, and a Pause menu (`Esc`) that actually freezes the simulation, not just the screen.
- **Named Recurring Visitors** — on top of the ordinary anonymous foot traffic, a real, individually-named visitor occasionally shows up, picks a favorite fish (weighted toward pricier/rarer ones), and remembers it. If they come back and that fish is genuinely still around, they donate generously and light up — and the fish gets its own memory line for it. If their favorite isn't there, they barely donate at all. Persists across saves.
- **Save/Load** — name a save once and `P` keeps saving into it; the Load menu can Rename, Duplicate, or Delete any save.
- **Cloud Saves** — optional: set up a Cloud Key from Settings to sync a named save to the cloud and restore it again on a different machine. No account/password — the key itself is the credential, so keep it somewhere safe.
- **Main Menu, anytime** — `Ctrl+C` pauses and returns to the Main Menu from anywhere (even from inside another menu), with a Resume button to pick your session back up exactly where it was, or New Aquarium/Load/Settings/Help/Quit if you'd rather not.
- **Achievements** — 11 account-wide milestones (a first friendship, a first baby, setting up Cloud Saves, ...) that survive a New Aquarium or a Load, since they're tied to the machine, not any one save. Always transparent — every name and description shows whether it's unlocked or not.
- **Random Events** — about once every 8 days, something happens on its own: a stray fish wanders in and stays for free, a storm rolls through (a real live event now — every awake fish heads for the nearest container and huddles there until it passes), a few dollars turn up in the gravel, or a fish does a little spin for no reason.
- **Dreams** — sleeping fish occasionally dream, shown as a 💭 next to their 😴 and clickable into a small looping animated scene. Personality leans which kind (Explorer → Fantasy, Greedy → Food, Shy → Home, Friendly → Friendship, Lazy/Playful → Happy) about 60% of the time; the rest is spread across the others. A fish's own memory shapes it further — a recent shark scare, a recent moment with its Friend, or a tankmate it's lost can all resurface in a dream. A nightmare is the one dream with real consequences: the fish wakes up scared after 5 seconds, then quietly relocates to sleep beside a Friend if it has one.
- **Fish Memory Log** — every fish keeps its own diary in its Inspector (up to 10 entries, oldest dropped first) — a favorite treat, waking a friend up, meeting a tankmate for the first time, becoming friends or rivals, surviving a storm, growing into a Juvenile, a tankmate that isn't around anymore. A baby genuinely sleeping — or swimming — beside its own real parent gets its own line for it, its very first time settling at its favorite spot gets a baby-voiced "the {Decoration} is really big" instead of the ordinary line, a wandering baby that drifts over to a real ambient bubble and catches it gets "I chased a bubble today," and two babies that happen to swim close together occasionally spontaneously race (a cosmetic 💨 burst of speed, not an actual destination) and both get "X challenged me to a race." A handful of moments are too important to ever scroll off, and stay pinned as **Lifelong Memories** instead: being born, growing into an Adult, having a child, a first Best Friend, making it home from a Lost Adventure. Long-lived fish also occasionally **reflect** on how long they've been around (one year, and beyond) — pure flavor, no gameplay effect.
- **Cheat Console** — press `` ` `` for a typed-command console meant for testing. Every line is compiled with RestrictedPython: a single expression (such as `spawn_fish("Goldfish")` or `set_money(500)`) shows its return value, and anything else — an assignment, several statements — runs with `print()` captured. Named commands are ordinary Python functions and call the same code the Shop and Inspector use. Type `help()` for the full list.

## Building a standalone executable

From the repo root, with the runtime packages above installed, plus PyInstaller. Install `miniaudio` first if the frozen build should include sound (PyInstaller only bundles it when it is importable at build time).

```bash
python -m pip install pyinstaller miniaudio
pyinstaller --noconfirm --onefile --console --name TermQuarium --icon icon.ico --add-data "sounds:sounds" aquarium.py
pyinstaller --noconfirm --onefile --console --name update --icon icon.ico update.py
```

`--add-data "sounds:sounds"` is the form PyInstaller accepts on Linux, macOS, and Windows (the colon is the source/dest separator; a Windows drive letter such as `C:\` is not treated as that separator). It bundles the `sounds/` directory at the top of the frozen app, which is where `termquarium/sound.py` looks when `sys.frozen` is set. `--console` keeps a terminal attached, which the game needs. `--icon icon.ico` is applied on Windows and macOS; on Linux PyInstaller prints that it is ignoring the icon and still writes the binary.

Outputs:

| Platform | Game | Launcher |
|---|---|---|
| Windows | `dist/TermQuarium.exe` | `dist/update.exe` |
| Linux, macOS | `dist/TermQuarium` | `dist/update` |

Run `dist/TermQuarium` (or `dist/TermQuarium.exe`) directly. The frozen launcher looks for a sibling named `TermQuarium.exe` (`termquarium/updater.py`'s `DEFAULT_EXE_NAME`), which is the Windows install layout: shortcuts launch `update.exe`, and that starts `TermQuarium.exe` in the same folder. On Linux and macOS, play from source with `python aquarium.py`, or run the `dist/TermQuarium` binary itself.

`.gitignore` excludes `*.spec` and `*.iss`, so the commands above are the build that works from a clone. The published installer, [TermQuarium-Setup.exe](https://github.com/youssefahmed2017/TermQuarium/releases/latest), is built on Windows with Inno Setup from those two executables. A per-user install (`PrivilegesRequired=lowest`) lets the launcher replace `TermQuarium.exe` without an admin prompt.

## Auto-updates

Installed shortcuts launch `update.exe`, not `TermQuarium.exe` directly. On
each run it applies any update staged on a previous launch (a fast local swap —
you can't overwrite a running exe on Windows, which is exactly why the launcher
is separate), starts the game, and — at most once a day, in a detached
background process — checks [termquarium.vercel.app/version.json](https://termquarium.vercel.app/version.json) and downloads
any newer build to stage for next time. Every failure (offline, bad download,
checksum mismatch) falls through to launching the installed build, so the
updater can never stop you from playing. `python update.py --skip` bypasses the check.

The decision logic lives in `termquarium/updater.py` (standard library only). `update.py` is the glue that resolves paths and starts the game.

**Cutting a release:**

1. Bump `GAME_VERSION` in `termquarium/constants.py` to the new version. If you keep a local Inno Setup script, set its `MyAppVersion` to the same string.
2. Build `dist/TermQuarium.exe` and `dist/update.exe` (above), and the installer if you have one.
3. Upload the new `TermQuarium.exe` to the release URL, compute its SHA-256
   (`sha256sum dist/TermQuarium.exe`), and update `website/version.json`'s
   `version`, `url`, and `sha256`. Deploying the site publishes the manifest;
   installed clients pick it up within a day.

## License
[MIT-NC](LICENSE) — Free to use, modify and distribute. Commercial use requires permission.
