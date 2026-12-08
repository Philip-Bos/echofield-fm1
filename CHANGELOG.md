# Changelog

## Next

- **Bank Select no longer scrambles the sound** (#8). MIDI CC 0 (Bank Select, which keyboards such as the Arturia
  KeyStep 37 send) set every parameter that has no CC of its own at once: START and END, the tape's WOW, FLUTTER,
  AGE and HISS, FILTER, the ORACLE, the mode and more. CC 0 now changes nothing.
- **The DRIFT ORACLE follows a MIDI clock** (#11). With a clock coming in (over USB or the 3.5 mm jack), the oracle's
  new notes and chords fall on the clock's beats, longer ones on its bar lines, and a faster clock moves it faster.
  ACTIVITY still sets how often it moves; without a clock it keeps its own time, as before.

## The companion and the flasher, 17 November 2026

- **What's new in the companion follows this changelog** (it had stopped at 0.2.7): the newest versions first, the
  earlier ones folded away.
- **The flasher explains M-Flasher** in a card of its own, "Coming from another firmware? M-Flasher": for an FM-1 whose
  firmware doesn't answer installers (one behind M-Bootloader, say), with the steps, and why to leave M-Bootloader off
  on the newer FM-1.

## 0.2.15

- **The starter sounds come with the firmware.** At the first start after a new install (no ECHOFIELD bank on the
  FM-1 yet), ECHOFIELD puts its 8 starter sounds in by itself, so they are there whatever installed it: the flasher,
  The Firmware Hub, M-Flasher. An update, or a bank you emptied, is never touched. The flasher's "All 14" adds the
  other 6 to a bank of factory sounds.
- **M-Flasher** in the install notes (README, the flasher, the manual): for an FM-1 running a firmware the flasher can't
  find, one behind M-Bootloader for example.

## 0.2.14

- **Hold notes for drones** (#7). Hold **ENV** on any page to turn LATCH on or off; the header shows LATCH while it
  is on. Play a chord and it keeps sounding after you let go; the next chord replaces it, keys added while others are
  still down join it, and pressing the one note held again stops it. Turning LATCH off lets everything go. (LATCH used
  to toggle each key on its own, and was only on ENV → KEYS.)

## 0.2.13

- **The screen reader hears everything** (fm1-reader, #2). Before, ECHOFIELD only spoke its pop-up messages (SAVE,
  SEQ, REC, OCT±). Now it also says each page with its knobs when you change pages, K1–K4 and SELECT with their
  values as you turn them, PLAYING / STOPPED, the FX punch-in effects, the help when HOME is held, and the whole
  screen when the reader asks for it.

## 0.2.12

- **Record the FM-1 with its own volume down.** A new **AUDIO** page (**GLO** twice; STORAGE is now three presses)
  has OUTPUT, moved there from SYSTEM, and **USB**: on **MASTER** (as before) the USB recording follows the MASTER
  knob; on **FIXED** it stays at OUTPUT's level whatever MASTER is, so the headphones and speaker can be turned down,
  or off, while the computer records. Kept with the settings. The headphones' stereo-width limiter follows MASTER
  there, so they stay clean.
- **FX → OUTPUT is now MIX,** redrawn so it says what it does: WIDTH as the sound's spread from L to R, LEVEL as this
  sound's volume beside what comes out now (red with LIMIT while the limiter holds it). Both are kept with presets;
  the FM-1's own level is under GLO → AUDIO.
- **The tape reels turn calmly** on FX → TAPE, about a third of a turn a second, instead of strobing.

## The companion and the flasher, 13 November 2026

- **They find the FM-1 under any port name.** macOS names a USB MIDI port from its own memory of the device, and the
  FM-1 firmwares share one USB id, so on a Mac that has run another firmware, ECHOFIELD's port can carry that
  firmware's name. The installer found the FM-1 anyway, but the companion said "FM-1 not found" and the flasher could
  not put the sounds on ("it did not answer for the sounds"). Both now also ask any port that answers as an FM-1, as
  the installer does. Nothing to install: the web pages have it.

## 0.2.11

- **Installs from The Firmware Hub finish cleanly.** ECHOFIELD's identity is now **FM-1_324**, the same to every
  installer. Before, a plain identity request got FM-1_324 and only installers that asked for more got the whole
  FM-1_3246…, so the hub's installer wrote ECHOFIELD and then reported "mismatch: installed, but the device reports
  FM-1_324". The version is still in the package's name and on the FM-1's own screen.

## 0.2.10

- **Newer FM-1s save again.** FM-1s sold since the autumn (mostly from AliExpress) have a UC25HQ80 flash chip (JEDEC
  B36014) instead of the Puya P25Q80 (856014). ECHOFIELD only knew the Puya, so on those units it could not save
  presets, settings or samples, nor back up. It now takes both.
- **Found by M-UPGRADE 3.11 again.** M-VAVE's updater (3.11, 3 November) refuses an identity with more than three
  digits, so a plain identity request now gets FM-1_324 and the whole identity (FM-1_3246…) goes to installers that
  ask for it, as the flasher, tools/flash.py and the Firmware Hub do. The flasher already takes the fast install of
  firmwares whose update loader offers it.
- **Sounds go on reliably.** Putting several samples on in a row (the flasher's sounds step, tools/efsounds.py, the
  companion) could lose about one in nine ("stopped asking for data"): the FM-1 holds one incoming frame, and the
  next sample's request could arrive while it still had the last. The computer now sends a request again when the
  FM-1 did not take it, and waits for it before the next.
- Built on fm1-base of 5 November 2026 (35a0348, felucca-bsp 41a6e86), thanks to everyone who contributed to them.
  firmware.json describes ECHOFIELD for firmware hubs. fm1-base's newer update of felucca-bsp (its fast install, the
  SysEx input queue, the flash gate) waits: with it, the FM-1 refused the installers' package check every time on
  hardware, so nothing could be installed over it.
- The browser emulator plays in tune in browsers that run audio at 48 kHz (fm1-base's resampling).
- The emulator has the companion's **sample editor** under the panel: drop in or record a sound, trim it, pick a
  quality, hear it as the FM-1 will play it and put it in a slot; listen to, export, rename and delete samples, and put
  factory sounds back. The samples stay in the browser until **Factory reset**.
- The emulator always starts with **all 14 factory sounds**. Before, a second visit could find them all DAMAGED (the
  page kept the bank's directory but not the samples) and the bank stayed empty.

## 0.2.9

- **Follows MIDI clock.** START and STOP from a host (FM-1 Relay, a DAW, another FM-1) play and stop the endless
  sound, so ECHOFIELD starts and stops with the rest of a rig. While a 24 PPQN clock comes in, **PULSE** steps on the
  clock's grid (its 1/16, 1/8 or 1/4, whichever is nearest the pace EVOLVE sets) and is put back on the beat every
  quarter note, and the **delay** time snaps to the note value nearest the TIME knob (1/16 to 1/2, triplets and dotted
  included). Half a second without a clock and ECHOFIELD keeps its own time again. Nothing to set: any channel works.

## 0.2.8

- A package identity of its own: **FM-1_3246…** ("ECHO" on a phone keypad), so the Firmware Hub and the update tools can
  tell ECHOFIELD apart. Up to 0.2.7 it was FM-1_47…, a prefix FRASIL already uses. Nothing else changes: presets,
  settings and samples stay, and the flasher still recognises an FM-1 running an older ECHOFIELD.
- Releases are built and signed on GitHub from the tagged source (fm1-build), and listed on the Firmware Hub.

## 0.2.7

- No more crackle on the headphone output at high volume. The FM-1's headphone amplifier, loaded by headphones, breaks
  up when left and right swing far apart at high level, and ECHOFIELD's wide reverb does exactly that. A stereo-width
  limiter on the output keeps (L − R) / 2 under −17 dBFS. It only acts near full MASTER.
- Diagnostics for hardware testing (all off by default): a test tone that follows MASTER, a mono output, the side
  limiter's ceiling, and render timing in STATS. See [DESIGN.md](DESIGN.md).

## 0.2.5

- **OUTPUT** (GLO → SYSTEM, knob 4): a ceiling on everything the FM-1 puts out, 50–100 %, **80 %** by default. USB
  audio carries what the headphones get.

## 0.2.4

- Fixed: long reverbs with shimmer (RAIN CATHEDRAL, GLASS CHOIR) built up a hidden DC offset in the shimmer's
  feedback until the limiter held it. It used up the headroom, so recordings over USB clipped. There are now DC
  blockers in the shimmer loop and on the output, with a test.

## 0.2.3

- USB audio level setting (replaced by OUTPUT in 0.2.5).
- ▶ on the companion's Samples page always plays the sample you click, even if the FM-1 switched sample since.

## 0.2 – 0.2.2

- **Both cores** render the grains, the hot loops run from RAM, and the grain loop uses integer arithmetic: no more
  crackle when playing hard (render peak 28–54 % on hardware, no dropouts).
- **LISTEN:** hear a sample as it is, before the grains change it (EDIT on the SAMPLE page; EDIT + a white key while
  held).
- **The emulator:** the whole firmware compiled to WebAssembly, on a drawn FM-1.
- **The flasher** is its own page, on computers only, and puts the factory sounds on after installing.
- **The companion:** a manual with a quick start, a new Sound page (waveform, modes, big knobs, an XY pad, every
  effect on view), and recording (a new sample from any input; takes of the FM-1 itself as WAV files).
- 0.2.2 fixed LISTEN reading past the end of a sample.

## 0.1 – 0.1.1

- First release: the granular engine with its six modes, the DRIFT ORACLE, performance effects, RANDOM with locks,
  RESAMPLE, a 16-slot sample bank in its own ADPCM format, presets and the session kept across restarts, the companion
  app (samples, sound, screen mirror) and the safe installer.
