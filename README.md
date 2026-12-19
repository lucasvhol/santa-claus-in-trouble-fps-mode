# Santa Claus in Trouble: first-person mode (Blizzard)

A mod for the Steam HD release of *Santa Claus in Trouble* that plays its levels in first person: eight weapons made
for it, creatures that hunt, throw and warp, a parry, four difficulties, its own sounds.

It is a `d3d9.dll` that the game loads from its own folder. It is its own project: the platform mod it grew out of
(SCIT HD Enhanced) is a separate one, and only one of the two is installed at a time, since both are a `d3d9.dll`.

## Installing

Download `SCIT-Blizzard-Setup.exe` from the Releases page and run it with the game closed. It installs, updates and
uninstalls the mod. It needs Santa Claus in Trouble (HD) on Steam, version of July 2023. The installer is not signed:
Windows may warn about an unknown publisher, and with Smart App Control on, Windows blocks the mod.

This is an early beta.

## What it changes

- The main menu gets **Blizzard**: choose the levels (the original 20, or one of the extra sets if they are built),
  the chapter and the level, then Start. A level further on starts with the weapons the levels before it hold.
- The game's own **Start Game** stays the original platform game.
- **Mod Options** holds the mode's settings: creatures (Easy to Nightmare), weapon view, crosshair, effects, sound,
  the parry key, screen and soundtrack. They are kept in `scit-blizzard.toml`, the log is `scit-blizzard.log`.

## Building

Windows, 32-bit, MSVC 2022 and Rust (the i686 MSVC target).

```
cmake -S . -B build/win32-relwithdebinfo -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build/win32-relwithdebinfo
ctest --test-dir build/win32-relwithdebinfo
```

`SCIT_BLIZZARD` is ON here: the build is the first-person mod alone. The source still holds the platform mod's code
it was split from; what the first-person mod does not use is switched off by that option and will be removed step by
step.

## Licence

MIT, see `LICENSE`. The carols are old tunes out of copyright in the mod's own arrangements (`tools/make_carols.py`,
`tools/make_laments.py`).
