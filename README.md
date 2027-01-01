# Call of Duty: Black Ops (2010) on Lutris

Offline campaign and Zombies on openSUSE Tumbleweed, using an already extracted copy of the game. No game files are included.

Compiled by sigkill0x00.

**Tested on:** Ryzen 7 7700 (Radeon 780M, RADV), Lutris 0.5.23, GE-Proton.

## Documentation

- [Keybindings and console commands](KEYBINDINGS.md)
- `config.cfg`: the game config with those bindings

## 1. Install packages

```bash
sudo zypper in lutris winetricks wine \
  Mesa-dri-32bit libvulkan_radeon-32bit libvulkan1-32bit \
  libpulse0-32bit libOpenAL0-32bit libgnutls30-32bit
```

Install GE-Proton with ProtonUp-Qt, choosing Lutris as the target.

## 2. Add the game in Lutris

Use **+ → Add locally installed game**, with the **Wine** runner.

| Setting | Value |
|---|---|
| Executable | `BlackOps.exe` (campaign and Zombies) |
| Wine prefix | A new folder used only for this game |
| Arguments | `-noforcemaccel -noforcemparms` |
| Wine version | GE-Proton |
| DXVK, D3D Extras | On |
| Esync, Fsync, FSR, BattlEye, Easy Anti-Cheat | Off |
| Environment variable | `DXVK_FRAME_RATE=90` |

## 3. Enable the console

With the game closed, go to the game's `players` folder:

```bash
cd "<game folder>/players"
cp config.cfg config.cfg.bak
chmod 644 config.cfg
sed -i 's/seta monkeytoy "1"/seta monkeytoy "0"/' config.cfg
chmod 444 config.cfg
```

The read-only flag stops the game from undoing the change. Run `chmod 644 config.cfg` before changing settings in-game.

## 4. Play Zombies offline

The Zombies menu may fail with "server is not available". From the main menu, press `~` and load a map directly:

```
devmap zombie_theater
```

Map names are listed in [KEYBINDINGS.md](KEYBINDINGS.md#zombies-maps).

## Troubleshooting

| Problem | Try |
|---|---|
| Crash on launch | Check the 32-bit Vulkan and Mesa packages, or another GE-Proton build |
| No sound | `winetricks xact` in the game's prefix |
| Jittery mouse | Lower the frame cap to 75 or 60 |
| Blur when aiming | `seta r_dof_enable "0"` in `config.cfg` |
| Texture glitches | Turn anti-aliasing off |
| Console will not open | Check that `monkeytoy` is still `0`, then click inside the game window |

## Sharing logs

`lutris -d` prints your environment variables, including any API keys. Filter them out first:

```bash
lutris -d 2>&1 | grep -v 'umu.__main__:78' > lutris-bo1.log
```
