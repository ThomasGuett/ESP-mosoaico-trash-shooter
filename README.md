# Space Sweeper

A retro arcade shooter for **ESP-Mosaico**. Space is filling up with rubbish: steer your ship,
blast the falling trash, then shoot down the garbage ship that is dumping it.

| Title | Trash wave | Garbage ship |
| --- | --- | --- |
| ![Title screen](screenshots/title.png) | ![Falling trash](screenshots/wave.png) | ![Boss fight](screenshots/boss.png) |

*Screenshots from the simulator.*

## How to play

Your ship **fires by itself**. You only steer, left and right.

| To | Do this |
| --- | --- |
| Steer | Tilt the device left or right, or drag on the screen |
| Start, go to the next level, retry | Tap |
| Pause | Tap the pause mark at the top |
| Resume | Tap anywhere |
| Start over | Tap **New game** on the title screen, then tap again to confirm |

**Tip:** while the "LEVEL n" card is shown, hold the device the way you want "straight ahead"
to be. Tilt is measured from that position.

### A level

1. **Trash wave.** Destroy what falls. Trash that hits you does damage; trash you miss costs
   nothing.
2. **Warning.** The garbage ship is on its way.
3. **Boss fight.** Shoot the garbage ship until it blows up.

Cans and bottles come first. Bags appear from level 2, tyres from level 3, barrels from level 5
and fridges from level 8. Trash and garbage ships get tougher every level.

### Staying alive

- Damage drains the **shield** (SH) first, then the **hull** (HP). An empty hull ends the run.
- The shield recharges after 4 seconds without a hit.
- Retrying restarts the level you were on with a repaired ship.

### Power-ups

Some destroyed trash drops a power-up. Fly into it to collect it. Power-ups reset every level.

| Colour | Effect | Limit |
| --- | --- | --- |
| Yellow bolt | Faster firing | 4 |
| Orange | One more cannon | 4 cannons |
| Blue | Shield refilled and overcharged by 50% | |
| Pink | More damage per shot | 4 |
| Green cross | Repairs 35% of the hull | |

### Ranking up

Destroyed trash gives XP. Each new rank adds 12 hull and 8 shield, permanently. Your rank, XP
and level are saved when a level ends.

### Screen

- Top: level, pause mark and rank. The purple bar is your XP towards the next rank.
- Below it: how much of the trash wave has appeared, or the garbage ship's health.
- Bottom: shield and hull bars. On the right, the number of cannons, with marks for fire rate
  and damage upgrades.

## Sound

The game has sound effects for combat, damage, power-ups and level events.

## LED lights (optional, experimental)

With an **Interaction module** in either slot, its six LEDs follow the game. The game plays the
same without one. This feature has not yet been confirmed on hardware.

| Moment | LEDs |
| --- | --- |
| Title | Slow cyan comet |
| Level card | Fill up green |
| Wave and boss | Number lit shows the hull: blue while the shield holds, then green, yellow, pulsing red |
| Trash destroyed | Orange blink on the two end LEDs |
| Shield hit / hull hit | Cyan / red flash |
| Power-up / rank up | Flash in the power-up's colour / gold |
| Boss warning | Pulsing red |
| Boss destroyed, level clear | White fade, then rotating rainbow |
| Game over | Breathing red |
| Paused | Dim amber |

## Install

You need an ESP-Mosaico in **Vibe Mode** (version 0.2.0 or newer), a USB cable and a computer
with Python 3.10+ and Git.

1. Download [`firmware/space_sweeper-system-update.irisfw`](firmware/space_sweeper-system-update.irisfw).
2. Set up the [ESP-Mosaico Vibe](https://github.com/esp-mosaico/esp-mosaico-vibe) workspace,
   following its README:

   ```sh
   git clone https://github.com/esp-mosaico/esp-mosaico-vibe.git
   cd esp-mosaico-vibe
   git checkout 1fbf0f704e8a30d2acdc7d4416d5895cfc96dd45
   git submodule update --init submodule/esp-mosaico-utils
   ```

3. Connect the device and install:

   ```sh
   python mosaico.py iris system-update --bundle /path/to/space_sweeper-system-update.irisfw
   ```

On a blank or unverified board, run `python mosaico.py recover` first.

Installing **replaces the application on the device** and writes the partition table. Do not
flash the file with `esptool` or `idf.py flash`: it is an update bundle, not a raw image.

To check your download, run `shasum -a 256 -c SHA256SUMS` in this folder.

## Version

0.2.0 (the update tool reports the firmware as 0.1.0) for ESP-Mosaico (ESP32-S31). Built with [ESP-IDF](https://github.com/espressif/esp-idf)
and [Raylib Lite Engine](https://github.com/espressif2022/raylib-lite-engine) 0.1.1.
