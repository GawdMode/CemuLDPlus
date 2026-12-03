<h1 align="center"><img src="docs/logo.png" alt="Cemu LD+ for Android" width="640"></h1>

An **unofficial** build of [SSimco's Cemu for Android](https://github.com/SSimco/Cemu) made for **LEGO Dimensions**:

- **Lighting fix:** on the regular build, lighting is stuck in a square around your character and everything else
  goes dark. Here the whole level is lit, at 720p and higher resolutions.
- **Toy Pad on the second screen** (for example the AYN Thor's bottom screen) with every character and vehicle
  ready to place, pictures, Toy Tags, franchise logos, search and every figure's abilities.
- **Better sound:** fixed sound filter, balanced left/right with a simple reverb, and an optional volume boost.
- **Newer, faster Cemu (build 30):** based on the current official Cemu (November 2026) instead of the April
  version, plus some speedups ported from [Fractal](https://github.com/dfdx047/Fractal). See *Performance* below.
- **Its own icon (build 32):** a red brick on a blue vortex, so it's easy to tell apart from regular Cemu on your
  home screen.
- **Frame generation (build 34):** a smoother picture with Lossless Scaling's frame generation, for example 30 FPS
  shown as 60. You need your own copy of Lossless Scaling. See *Frame generation* below.

Everything else matches SSimco's Android Cemu, including the built-in emulated Toy Pad.

> This project used to be called **Cemu Light Fix**. Old links and the installed app keep working: new builds
> install as an update over Cemu Light Fix and keep your saves and settings.
>
> This is a community build. It is not made by, or affiliated with, SSimco or the Cemu team.
> Please don't report problems with this build to them. Use this repo's [Issues](../../issues) page instead.

## Download

**[Download the latest Cemu-LDPlus.apk](../../releases/latest/download/Cemu-LDPlus.apk)**

All builds are listed on the [Releases](../../releases) page.

## Install

1. Download the APK on your Android device and open it. If Android asks, allow installs from your browser or file manager.
2. It installs as a **separate app called "Cemu LD+"**, next to your regular Cemu. Your regular Cemu and its saves are not touched.
3. Open Cemu LD+ and add your games folder, the same way as in regular Cemu.

Requires a 64-bit (arm64) Android device running Android 11 or newer, the same as SSimco's build.

**Installed build 1 or 2?** Those two were signed with throwaway keys, so Android won't update them
("package conflicts with an existing package"). Copy your save out of Cemu LD+ first (see below,
copying to regular Cemu or your Downloads folder), uninstall Cemu LD+, then install the newest build and
copy the save back. Build 3 and later can all be installed as normal updates.

## Known issues

- **Graphics glitches (stretched or "warping" shapes):** these usually come from the GPU driver. If you use a custom
  driver (for example a Turnip build), try the default system driver or a different Turnip version and see if they
  go away.

- The intro logos take about 45 seconds before you can skip. That's the game's own timed logo sequence, not
  loading (the game reads almost nothing from disk while they're shown), so it can't be shortened without
  patching the game itself. Copying your shader cache from regular Cemu (see below) removes extra delay on first runs.

Not a bug: side-quest characters in the Adventure Worlds (for example Hans Moleman in Springfield) only play a short
greeting sound and then speak in text. That's how the original game works too.

## Important: game profile settings (CPU mode)

Cemu LD+ is a separate app, so it starts with its own default settings. On the game list, **long-press LEGO
Dimensions → Edit game profile** and pick the **CPU mode**:

- **Multi-core recompiler** (recommended from build 26): runs the three emulated Wii U CPU cores at the same time,
  which gives a clearly better frame rate in the open worlds. Before build 26 this mode made the sound crunchy. That's
  fixed now (see *Multi-core fixes* below).
- **Single-core recompiler** with **Thread quantum: 100000**: the safe fallback. Slower in the open worlds, but use it
  if multi-core crashes or misbehaves for you, and please report it.

These are tested on an AYN Thor. If you use a custom GPU driver in your regular Cemu, pick the same one here too.

## Too quiet? Use the volume boost

LEGO Dimensions mixes its sound very quietly, so even at full volume it can be hard to hear on a handheld. In
**Settings → Audio**, first make sure **TV volume** is at 100%, then raise **TV volume boost (Cemu LD+)**
(+3 to +18 dB). A limiter turns loud moments down slightly instead of letting them crackle. Start with +6 dB.

**Sound stutters in busy moments?** Raise **Latency** in Settings → Audio (for example to 100 ms or more). A bigger
buffer rides out short slowdowns. Turning off the *60FPS* graphic pack also lowers the load.

## Higher resolutions (1080p and up)

From build 16 the lighting fix also works with the community **Resolution** graphic pack (tested at 1920x1080 on an AYN Thor):

1. Open **Graphic packs**. If LEGO Dimensions isn't listed, download the community graphic packs there first.
2. Open *LEGO Dimensions → Graphics → Resolution*, turn it on and pick a resolution, for example **1920x1080**.

Shadows are drawn at the higher resolution too, so they get sharper. Higher resolutions need more GPU power: if the
game slows down, try **1600x900**, or go back to **1280x720 (Default)**. If lighting looks wrong at a higher
resolution, please open an [Issue](../../issues) with your log.

## Frame generation (smoother picture)

From build 34, Cemu LD+ can add generated in-between frames so the game looks smoother than it runs. It uses the
frame generation of [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/), a paid
Windows app. Its shaders are not included here: you point Cemu LD+ at `Lossless.dll` from your own copy. The DLL
is only read, never run.

**Setup (once):**

1. On your Windows PC, open Steam, right-click **Lossless Scaling** → **Manage** → **Browse local files**, and copy
   `Lossless.dll` to your device (USB cable, cloud drive, anything that works for you).
2. In Cemu LD+, open **Settings → Graphics settings → Frame generation (Lossless Scaling)** and tap
   **Select Lossless.dll**. It checks the file and says *Installed*.
3. Turn on **Enable frame generation**.

**Recommended for LEGO Dimensions:**

- Turn **off** the *LEGO Dimensions → Mods → 60FPS* graphic pack, so the game holds a steady 30 FPS.
- Use **Frame multiplier 2x** (with *Target frame rate* on *Fixed multiplier*) for 60 FPS on screen.
- To change it while playing, open the in-game menu (the back button): the frame generation controls are there.

Good to know:

- It only applies to the main (TV) screen, and it turns on VSync while active, because the screen paces the
  generated frames.
- It adds a little input delay, and fast-moving edges can smear a bit. That's how frame generation works.
- If the game slows down with it on, try **Motion estimation resolution 50%** first. If it still feels heavy, lower
  the Resolution graphic pack (for example to 1600x900) and use an upscale filter, below.
- The log shows how it's doing: look for lines starting with `[FrameGen]`, which list the frame rate on screen and
  how many of those frames were generated.

### Upscale filters: AMD FSR 1 and Snapdragon GSR

**Settings → Graphics settings → Upscale filter** now also offers **AMD FSR 1**, **Snapdragon GSR** and
**Snapdragon GSR EdgeDir**, with a **sharpness** slider. They only do something when the game renders at a lower
resolution than your screen (for example the Resolution pack at 1600x900 or 1280x720 on a 1080p screen): they
upscale more sharply than the default filter. At 1920x1080 on a 1080p screen there's nothing to upscale, so they
have no effect. Snapdragon GSR is made for phone GPUs like the Thor's and is the cheapest of the three.

## Toy Pad on the second screen (dual-screen devices)

On devices with a second screen (for example the AYN Thor's bottom screen), Cemu LD+ shows the emulated
LEGO Dimensions Toy Pad there while you play:

- The three pads with the figure on each spot, glowing in the colors the game sets (like the real pad's lights).
- **Every character and vehicle, ready to place.** No need to create figures first: tap any of them and it's made
  the first time you use it. Figures on the pad get a green check.
- **Franchise logos:** tap a logo to show just that franchise's characters and vehicles (each vehicle's three builds
  together), or **All** for everything A to Z. Logos with black lettering (Harry Potter, Midway, LEGO City Undercover)
  are shown in white so they stand out on the dark background.
- **Search:** tap the search box and type on the small keyboard that appears on the Toy Pad screen. It finds names,
  franchises and abilities.
- **Abilities:** hold any figure (in the list or on the pad) to see what it can do. For vehicles the card shows all three
  builds and their abilities side by side. Tap an ability to list everyone who has it, or use the **Abilities** button
  next to the search box to pick one (for example *Flying* or *Dig*). It works together with the franchise logos.
  While an ability is picked, **Put one on the pad** places a figure that has it in a free spot (your favorites first).
  In the ability list, a ✓ marks abilities a figure on the pad already has.
- **Favorites and team:** on a figure's card, tap the star to make it a favorite, or **Add to team** (up to 7).
  The **Favorites** and **Team** buttons next to the franchise logos show them. **Put team on pad** takes everything
  off the pad and puts your team on it in one tap (side pads first, then the center).
- **Recent:** the **Recent** button next to the franchise logos shows the figures you put on the pad most recently,
  newest first.
- When you rebuild a vehicle in the game, the pad shows the new build.
- **Building a new vehicle:** when the game asks you to build a vehicle and *place the model on the central panel*,
  place that vehicle on the center spot. If the game doesn't take it, place **Blank tag** (first in the vehicle list)
  instead: the game writes the vehicle onto it, just like a real pack's tag.
- Tap an empty spot, then a figure from your collection, to place it. Or tap a figure first, then a spot.
- Tap a figure on the pad for **Move** (then tap where it should go) or **Remove**.

It only appears when **emulated Toy Pad** is turned on in Cemu's settings. Your controller keeps controlling the game
while you use the touch screen.

**Pictures and background** (Settings → Emulated USB Devices → *Toy Pad on the second screen*):

- **Figure pictures:** the app doesn't include any game artwork. The first time a figure is shown, its picture is
  downloaded from the community [LEGO-Dimensions-NFC](https://github.com/skylandersNFC/LEGO-Dimensions-NFC) collection
  and kept in the `toypad/figures` folder inside the Cemu LD+ folder. Characters stand on a drawing of their
  Toy Tag from the [LEGO Dimensions Wiki](https://lego-dimensions.fandom.com/wiki/Toy_Tag), kept in `toypad/tags`.
  Franchise logos come from the [LegoToypad](https://github.com/harrysof/LegoToypad) project (`toypad/logos`). Without internet the figure's name is shown
  instead. To use your own picture for a figure, put it in that folder named by figure number (for example `1.png`
  for Batman, `1000.png` for the Police Car). You can turn the downloads off with the **Figure pictures** switch.
- **Download all pictures:** pictures are normally downloaded the first time each one is shown. Tap **Download all
  pictures** to save all of them (about 420 small files) in one go, so the Toy Pad shows every picture even offline.
- **Background:** tap **Choose background picture** to use any picture on your device behind the Toy Pad, or keep the
  built-in star map.

## Moving your save from regular Cemu

Copying leaves the originals in place, so you won't lose anything.

1. In regular **Cemu**, open the menu on the game list and tap **Open Cemu folder**. Android's Files app opens.
2. Go to `mlc01` → `usr` → `save` and long-press the **`00050000`** folder.
3. Tap **⋮** → **Copy to…** → **☰** → **Cemu LD+**, then open `mlc01` → `usr` → `save` and tap **Copy**.
   If Cemu LD+ already has a `00050000` folder there, delete it first.
4. **Emulated Toy Pad figures:** go back to the main **Cemu** folder, long-press **`emulatedUSBDevices`**,
   then **⋮** → **Copy to…** → **Cemu LD+** (top level) → **Copy**.
5. If you installed the game's update or DLC through Cemu's **Title Manager**, install them again in Cemu LD+.
6. **Shader cache (less stutter):** in the main **Cemu** folder open `shaderCache` → `transferable`, long-press
   **`0005000010194200.bin`** (that's the US game; other regions use their own number), also select the file with the same number
   ending in `_vkpipeline.bin` if there is one, then **⋮** → **Copy to…** → **Cemu LD+** → `shaderCache` →
   `transferable` → **Copy**. Cemu LD+ then starts with every shader your regular Cemu has already built,
   instead of building them again while you play.

## Reporting a problem

Open an [Issue](../../issues) with:

- your device and Android version
- the game and region (US / EU)
- what went wrong (a screenshot helps a lot)
- your log file: in Cemu LD+, open the game list menu, tap **Share log file**, and attach it

**Reporting stutter:** play a few minutes where it happens, then share the log. From build 24 the log lists every
slow frame (`[Hitch]`) and a summary every 10 seconds (`[Perf]`) with what that time was spent on: waiting for the game,
new shaders, textures, the GPU, reading game files and so on. That shows where the stutter comes from. From build 25 each
summary is followed by an `[Audio]` line (whether the sound output ran dry or had to be turned down) and a `[CPU]` line
(how busy each emulated Wii U CPU core was), and the game's threads are listed once after about 30 seconds and again
after 2 minutes.

## What the fix changes (technical)

Cemu only kept textures in sync when they start at the same memory address. LEGO Dimensions renders its
lighting and shadow data into textures that start partway inside a larger texture, so only the first piece
of the larger texture was ever filled in. That's why lighting only worked in a square around the player.

[`lightfix.patch`](lightfix.patch) adds tracking and copying for these "offset" textures. A pair is only
linked after checking with Cemu's address math that both memory layouts really line up. It also adds
depth↔color copies with offsets on Vulkan. It only links two textures after checking that their memory layouts really line up, and caches those checks.

### Higher resolutions (build 16 and later)

LEGO Dimensions draws its shadow maps as four 960x960 pieces stacked inside one 960x3840 texture. The community
Resolution pack scales the 960x960 pieces but has no rule for the 3840-tall texture, so the two ended up at different
sizes and couldn't be copied into each other: lighting broke above 720p. For LEGO Dimensions only, Cemu LD+ now gives
that texture the same scale as the pieces inside it, so the copies line up at any resolution.

### Half resolution effects (build 19 and later)

Some effects are drawn into 640x368 buffers and read back as 640x360 textures. The Resolution pack only scales the
640x368 version, so at higher resolutions the two couldn't be synced. When a 640x360 texture shares memory with a
scaled 640x368 buffer, Cemu LD+ now gives it the same scale.

### Smoother shader building (build 23 and later)

The first time an effect appears, Cemu builds a shader for it in the background. On Windows, Cemu runs those builder
threads at lower priority so they don't take CPU time from the game, but on Android they ran at the same priority and
competed with the game for the fast cores, so the frame rate dropped whenever many new shaders were built at once
(new areas, open worlds). Cemu LD+ now lowers their priority on Android too. Objects built in the background can take
a moment longer to appear the first time, but the game itself keeps running smoothly.

### Performance (build 30 and later)

Build 30 moves Cemu LD+ from the April 2026 Cemu to the official Cemu of November 20, 2026, merged into SSimco's
current Android port. That brings the Cemu team's work since April, including a much lighter render thread
(incremental state checks, faster shader and pipeline lookups) and faster ARM code for floating point stores. On top
of that, these changes come from [Fractal](https://github.com/dfdx047/Fractal), another Cemu fork for Android:

- **Turnip fence fix.** On Turnip drivers (including custom ones like PurpleVK), checking whether the GPU finished a
  command buffer blocks until it has, so the render thread waited for every command buffer. Each command buffer now
  writes a marker when it's done, and the fence is only checked once the marker says so.
- **Faster recompiled code.** The cycle counter stays in a CPU register, recompiled functions sit next to each other
  in one code area, and some common checks are shorter. Fractal measured about 5% in CPU-bound games.
- **Recompiler fixes.** Very large functions stay within ARM branch range, `stwcx.` on an unaligned address no longer
  crashes, fused multiply-add matches the real Wii U CPU, and `ps_nabs`/`dcbt` no longer fall back to the slower
  interpreter.
- **Precompiled pipelines.** Pipelines prepared at boot from the shader cache are built from the stored render state,
  so they're not thrown away and built again in game.
- **Flush-to-zero on Android.** Tiny floating point values are rounded to zero like on the Wii U and on PC builds.

Build 33 adds three small fixes:

- **Shader cache fix (from Fractal).** When the saved shader cache grew, Cemu could write part of its index into the
  wrong place. A damaged cache can use gigabytes of memory at startup, or treat every saved pipeline as broken and
  build them all again. Damaged entries in an existing cache are now dropped when it opens.
- **Lighter texture loading (from Fractal).** The texture upload buffer is no longer cleared before every texture
  is decoded into it, which saves a memory clear on the graphics thread each time a texture loads.
- **Sound accuracy (from official Cemu).** Surround multi-channel voices go to the right speakers, the GamePad's
  remix check looks at the right setting, and Wii Remote speaker effects are accepted.

### Frame generation, upscale filters and fixes (build 34 and later)

Ported from [Cemu Plus](https://github.com/danielcamilo1/cemu-plus) by danielcamilo1:

- **Frame generation.** The Lossless Scaling frame generation pipeline (originally
  [lsfg-vk](https://github.com/PancakeTAS/lsfg-vk), ported to an emulator by
  [Eden](https://git.eden-emu.dev/eden-emu/eden) / [Eden Duo](https://github.com/igawa6/eden-duo)) runs in Cemu's
  Vulkan renderer. Each finished TV frame is copied out of the swapchain, the optical flow passes run on it, and the
  generated frames are presented before the real one with FIFO presentation. It needs Vulkan memory model, float16
  and null descriptor support; the log says `frame generation (Lossless Scaling) support: supported` when the driver
  has them.
- **FSR 1 and Snapdragon GSR.** FSR runs EASU into an intermediate image and RCAS sharpening from it at output
  resolution; GSR is a single pass.
- **Games picked with the Android file picker are read with `pread`.** Before, the game file was read through a
  stream that stayed broken after one failed or interrupted read, and every later read of that file returned
  nothing, so the game worked with stale data.
- **Four times as many Vulkan descriptors.** Turnip drivers could run out of them in some games.

### Multi-core fixes (build 25 and later)

Fixes for **CPU mode: Multi-core recompiler**, where the three emulated Wii U CPU cores run on separate threads at the
same time:

- **Crunchy sound (build 26).** The game's sound is mixed in 3 ms pieces by an audio thread that runs on one of the
  emulated cores. Cemu only asked for the next piece once the previous one was finished, and silently skipped a piece
  whenever the audio thread hadn't gotten its turn yet. With multi-core, the audio thread often needed a bit longer than
  3 ms to get its turn in busy areas, so up to a third of the sound was skipped (the build 25 log showed 2090 of 3340
  pieces in 10 seconds). Now every missed piece is counted and made up, a few at a time.
- **Fast CPU cores (build 26, 31).** Phones mix fast CPU cores with slow power-saving ones, and often one fastest
  core (the AYN Thor: 3 slow, 4 fast, 1 fastest). Android sometimes put an emulated core that wasn't fully busy on a
  slower CPU, so it fell behind. The emulated cores are kept on the fast CPUs, and from build 31 emulated core 1,
  which runs the game's main thread and limits the frame rate in busy areas, gets the fastest CPU to itself. The
  render thread and the first pipeline compile thread use the other fast CPUs, the rest of the compile threads the
  slow ones. The log lists which CPUs each one got.
- **Memory order on ARM (build 25).** Games use `sync`/`lwsync` instructions to make sure data written on one core is
  complete before another core reads it. On a PC the processor keeps that order anyway, so Cemu skips those
  instructions. ARM processors can reorder memory accesses, so in multi-core mode Cemu LD+ turns them into real memory
  barriers.
- **Memory order after locks (build 27).** Games also use `isync` after taking a lock or waiting for a flag, so the
  data they read next isn't read too early. In multi-core mode that's now a load barrier too. A null-pointer crash in
  the Wizard of Oz world may have been caused by this; the crash log now also names the game thread and emulated core.
- **Background pipeline building (build 27).** Pipelines needed during gameplay are built in the background while the
  game skips that draw. The extra compile threads now use the slow power-saving CPUs, so a burst of new pipelines
  doesn't slow down the game and renderer on the fast ones. The `[Perf]` line shows how many were built in the
  background and whether any had to be made again.
- **Voice protection (build 25).** Cemu refused the game's "don't touch this voice while I change it" calls whenever a
  sound frame was being mixed, even when the call came from another core. Now only calls from inside the mixer are
  refused.

### Vehicle tags (build 17 and later)

Vehicle and gadget tags keep their vehicle number unencrypted, with a marker that tells the game the tag is a
vehicle. Tags made by the Toy Pad screen in builds 13 to 16 were written like character tags instead, so the game
didn't recognize them as vehicles. New ones are written correctly, and older ones are fixed automatically the first
time they're placed.

### Sound filter fix (build 7 and later)

Cemu's per-voice low-pass filter subtracted its feedback term instead of adding it. That turned it into a
high-pass filter at roughly a third of the intended volume, so many voices and effects sounded thin and quiet.
LEGO Dimensions uses this filter on most of its sounds. It now works as a proper low-pass filter.

### Reverb (build 12 and later)

LEGO Dimensions sends many sounds to the Wii U's built-in reverb effect, which Cemu doesn't emulate. Cemu's
placeholder was meant to silence that effect but only silenced the left channel, so the right side came back
louder and dry. This build fixes the placeholder and replaces it with a simple room reverb, so the sound is
balanced again and those sounds get some space around them.

### Volume boost

An optional gain on the game's TV sound (Settings → Audio). From build 20 the output goes through a look-ahead limiter
(1 ms): when a peak would go over full scale it lowers the volume just enough and lets it back up over about a second,
instead of cutting off or reshaping the waveform (which sounded crunchy). It also catches peaks with the boost off.

So far it has only been tested with LEGO Dimensions on one device (AYN Thor). Other games that use the same
technique might also benefit, and might also have new issues. Reports are welcome either way.

## How it's built

[`.github/workflows/build.yml`](.github/workflows/build.yml) downloads SSimco/Cemu's `android` branch at a fixed
commit, merges the official Cemu main branch at a fixed commit into it (where both changed the same lines,
SSimco's side is kept and `lightfix.patch` carries the rest of the merge), applies `lightfix.patch`, builds the APK
on GitHub Actions, and publishes it to Releases. The full source for every build is that merge plus the patch in
this repo.

## Credits and license

- [Cemu](https://github.com/cemu-project/Cemu) by the Cemu team
- [Android port](https://github.com/SSimco/Cemu) by SSimco
- Recompiler speedups, the Turnip fence fix, the precompiled pipeline fix and a few other fixes ported from
  [Fractal](https://github.com/dfdx047/Fractal) by dfdx047 (MPL-2.0)
- Frame generation, the FSR 1 / Snapdragon GSR filters, the file picker read fix and the larger descriptor pool
  ported from [Cemu Plus](https://github.com/danielcamilo1/cemu-plus) by danielcamilo1. The frame generation code
  comes from [Eden](https://git.eden-emu.dev/eden-emu/eden) / [Eden Duo](https://github.com/igawa6/eden-duo) and
  [lsfg-vk](https://github.com/PancakeTAS/lsfg-vk) (GPL-3.0-or-later)
- [Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/) by THS, whose frame generation
  shaders are read from your own `Lossless.dll` (not included here)
- AMD FidelityFX Super Resolution 1 (MIT) and Qualcomm Snapdragon Game Super Resolution 1 (BSD-3-Clause)
- Lighting fix by GawdMode
- Figure pictures (downloaded on your device, not included here) from the
  [LEGO-Dimensions-NFC](https://github.com/skylandersNFC/LEGO-Dimensions-NFC) community collection (Chteupnin's assets)
- Franchise logos and the franchise and vehicle family lists from [LegoToypad](https://github.com/harrysof/LegoToypad)
  by harrysof (logos downloaded on your device, not included here)
- Character and vehicle ability lists from [LD-ToyPad-Emulator](https://github.com/Berny23/LD-ToyPad-Emulator)
  by Berny23 and contributors (MIT License; the notice is included with the data in the source)
- Toy Tag drawings (downloaded on your device, not included here) from the
  [LEGO Dimensions Wiki](https://lego-dimensions.fandom.com/wiki/Toy_Tag) community

Cemu is licensed under the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/), and the changes in
`lightfix.patch` are offered under the same license, except the frame generation files
(`src/Cafe/HW/Latte/Renderer/Vulkan/FrameGen`), which are GPL-3.0-or-later as stated in their headers. Because
the APK combines that code with the rest of Cemu, the APK releases from build 34 on are distributed under the
terms of the [GNU GPL 3.0](https://www.gnu.org/licenses/gpl-3.0.html), which MPL-2.0 allows as a secondary
license. The complete source is SSimco's and the official Cemu commits named in each release plus `lightfix.patch`.

You need your own legally obtained copies of your games. This repo does not provide games, keys, or game files.
