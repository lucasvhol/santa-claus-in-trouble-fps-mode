# Santa Claus in Trouble: first-person mode (Blizzard)

A mod for the Steam HD release of *Santa Claus in Trouble* that plays its levels in first person: eight weapons made
for it, creatures that shoot back from their paths or hunt you, a parry, four difficulties, its own sounds.

It is a `d3d9.dll` that the game loads from its own folder. It is its own project: the platform mod it grew out of
([Rewrapped](https://github.com/lucasvhol/santa-claus-in-trouble-mod), before: SCIT HD Enhanced) is a separate one. The two can be installed side by side.

## Installing

Download `SCIT-Blizzard-Setup.exe` from the Releases page and run it with the game closed. It installs, updates and
uninstalls the mod. Two things in it are up to you: **Extra levels** (*Rewrapped's levels too: 45 more*, made on your PC from the game's own files
in a few minutes) and **Add my music**. It needs Santa Claus in Trouble (HD) on Steam, version of July 2023. The installer is not signed:
Windows may warn about an unknown publisher, and with Smart App Control on, Windows blocks the mod.

This is an early beta.

## What it changes

- **Continue** goes on where you were. **New Game** shows the levels with their medals: finished, all presents, all creatures, and one for Hard or Nightmare.
- The page before a level has four choices: **Difficulty** (Easy to Nightmare), **Creatures** (on their path, where they shoot back from afar, or hunting),
  **Extra Creatures** and **Moves** (as the original game, or with a dash, a slide and hops). You also see the weapon you start with.
- **Levels**: the original 20, just as they are. With the extra levels: the Advent Calendar (24 doors, and one more) and The Long Way Home (20), with more
  creatures than in the platform mod where there were few. Rosso Rabbit's, if you own that game: run `scit-rosso.exe` once.
- **Checkpoint Travel**: on a checkpoint you have reached, or at the start of the level, press **T** (controller: **Y**) and go to any other, for what you missed.
- **Settings** holds the rest, with the weapon and the crosshair shown as you set them: weapon style (Detailed, Simple, Minimal) and view, effects, sound,
  keys, screen and soundtrack. They are kept in `scit-blizzard.toml`, the log is `scit-blizzard.log`.

## Co-op (beta)

Two Steam friends play any level together: **Co-op** in the main menu, then *Invite a Friend*. The one who leads chooses the level, the difficulty and the rules.

- **Shared**: presents, checkpoints, lives and creatures. Each creature fights whoever is nearer. You each have your own health, weapons and score, and you
  cannot hurt each other.
- **Team**: out of health you are frozen in ice, and your friend thaws you. Both frozen: back to the checkpoint, and it costs a life. **Free**: as when you play alone.
- **Both players need** this mod in the same version, and the extra levels ready to play those. It doesn't connect to the other two mods.
- It was tried with two copies on one PC, not yet between two.

## Building

Windows, 32-bit, MSVC 2022 and Rust (the i686 MSVC target).

```
cmake -S . -B build/win32-relwithdebinfo -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build/win32-relwithdebinfo
ctest --test-dir build/win32-relwithdebinfo
```

`SCIT_BLIZZARD` is ON here: the build is the first-person mod alone. The source is shared with Rewrapped and
[Double Trouble Deluxe](https://github.com/lucasvhol/santa-claus-and-rosso-in-trouble), so that a repair made for one reaches all three; what the
first-person mod does not use is switched off by that option.

## Licence

MIT, see `LICENSE`. The music was composed for the mods (`tools/scores`); the carols in it are old tunes out of copyright
(`tools/carol_tunes.py` says who wrote each).
