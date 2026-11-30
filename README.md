<div align="center">

# 🎛️ Softube Tape Plugin — Video Tool

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://alexandergratzer1706-rgb.github.io/softube-tape-plugin/)

[![system](https://img.shields.io/badge/SYSTEM-WIN_10%2F11-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-VERIFIED-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-5.1%2B-fbbf24?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Softube Tape drapes vocal stacks, drum buses, and full mixes in the warm, breathing character of distinct tape, letting you dial in saturation, and, and stereo width from a single, visual interface. Every is laid out for fast, tactile: drive the record head, watch the low end stay centered as compression blooms, and blend the processed signal against the dry with one knob. The plugin slots into Windows 10 and 11 hosts as VST, VST3, or AAX, with an engine that scales from lightweight tracking to high-precision renders. Accessible to engineers at any level, Softube Tape brings a finished, analog sheen to projects without leaving the session.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

** Voicings** — flip between A, B, and C tape curves, each bending record and playback EQ in its own direction so a drum bus, a vocal chain, and a master insert can each find their grain.

- **Drive With Auto-Compensation** — push the record head from gentle tint to full harmonic bloom; the output stage follows your move so the mix stays anchored while the texture grows.

- ** &, Split Apart** — depth and rate ride on independent faders, scaling with the selected so you can hint at a worn reel or keep the wobble purely ornamental.

- **Stereo Stability** — a low-end governor that keeps the bass centered as drive climbs, preventing the image from smearing when the saturation gets assertive.

- ** Up to 8x** — run the internal engine hotter than the session to tuck aliasing beneath the noise floor, or dial it back for lighter tracking duties.

- **Dry/Wet Blend** — fuse processed and untouched signal inside the plugin, no parallel bus or routing detour required.

- **Preset Browser** — save and recall tone recipes as `.sftape` files, organized in a folder you can back up, move, or share within the target project's ecosystem.

- **Offline Render Precision** — the engine shifts into a higher-precision mode when the host bounces or freezes, so the printed file carries the same character you heard in the room.

- **Tray Companion** — a background helper reports engine state and license status without stealing focus from the DAW.

## How It Works

Signal meets tape the moment you drop an instance onto a channel. Softube Tape reads the incoming, the record and playback path of the selected, and hands the result back to the host with latency reported and compensated.

Under the hood, curves (A, B, C) shape the record and playback EQ tilt before saturation is applied. Drive pushes the virtual record head from 0 to 24 dB, with output compensation riding alongside so the level you hear stays close to the level you sent. and are layered on next, scaled to the chosen so the modulation feels native to that deck rather than bolted on.

Stereo stability works on the low end as drive climbs, narrowing or widening the image to keep bass anchored and prevent smearing. The dry/wet blend folds processed and unprocessed signal together without asking you to build a parallel bus, so a single instance can move from subtle harmonic thickening to a fully committed tape tone.

runs the engine at 2x, 4x, or 8x to keep aliasing below the noise floor, and the offline render mode swaps in a higher-precision chain when the host bounces or freezes, so what you mix is what you print. Presets live as `.sftape` files in the user preset directory, recallable from the browser or via the SoftubeTapeCLI helper, and the tray service reports engine state so you always know which and setting is live.

## Workflow

Start by placing one instance on the source you want to shape: a drum bus, a vocal stack, a synth layer, or the full master chain. From there, the workflow is a simple loop of choose, dial, and compare.

**1. Pick the.** Choose A, B, or C to set the record and playback character before touching drive. Each model tilts the EQ and harmonic profile differently, so audition all on the same source with the dry/wet blend at 100% wet to hear the drift.

**2. Dial the drive.** Raise saturation drive from 0 to 24 dB and let the automatic output compensation keep the level matched. Push gently on individual tracks for cohesion; push harder on buses for audible glue.

**3. Add motion.** Introduce and using its depth and rate. Depth sets how far the pitch drifts; rate sets how fast. On sustained pads and bass, keep depth low so the modulation reads as texture rather than instability.

**4. Center the low end.** As drive increases, adjust stereo stability to pull low frequencies toward the center and keep the bass image from smearing. This is the single most useful on a busy master bus.

**5. Choose your engine.** For tracking and live monitoring, use the Low CPU engine. For mix inserts, Standard. For bus and master work, High. Save the engine with 8x for offline renders, where the higher precision pays off and the latency budget no longer matters.

**6. Blend to taste.** The dry/wet lets you parallel-process inside a single instance: keep a little dry signal for transient snap, or go fully wet for a saturated wall.

**7. Save and move on.** Store your settings as `.sftape` presets in the browser, copy them to the clipboard for fast reuse across, and recall them whenever a new mix needs the same starting point.

The result is a chain that feels tactile: pick a, set the drive, add a whisper of wobble, and let the tape do the rest.

## FAQ

### Does Softube Tape run on ARM64 Windows devices?

Softube Tape ships only as x64 binaries. On ARM64 Windows 10 and 11 devices it runs under the x64 layer, with a documented increase in CPU cost per instance. Native ARM64 builds are not currently published.

### Can Softube Tape store presets outside the default preset folder?

Yes. The preset browser reads from `%APPDATA%\Softube\Tape\Presets\` by default, and the `-export-preset` CLI flag writes `.sftape` files to any path the user has write access to. Import them back with the Paste Preset command.

### How does the offline render engine differ from real-time playback?

The offline render engine runs the same 8x oversampled chain but disables the host sync and click-free switching logic that real-time playback requires. Renders therefore match the audible processing chain without the real-time latency budget.

### Which tape model should I reach for first?

Start with the model that flatters the source, not the one you know best. Drums and aggressive buses usually bloom under the brighter, tighter curve; vocals and low-mid-heavy masters tend to sit better with the darker, rounder option. Print a short A/B of each on your actual mix bus before committing — the room, the genre, and the arrangement change the answer more than any spec sheet ever will.

### Why does my mix sound thinner after adding Softube Tape?

Tape saturation adds harmonics and can tilt perceived weight, so a low-frequency image that was already narrow can feel leaner once the drive comes up. Nudge the stereo stability upward and trim the dry/wet blend. If the low end still evaporates, back the drive down a few dB and let the curve do the coloring rather than the input stage.

### Can I use one instance across an entire session instead of per-track?

You can, but the character compounds fast. A single bus or master instance keeps the glue coherent, while per-track instances let you treat each source differently before summing. For larger, print the heavy per-track passes and bypass the live instances to keep CPU headroom for the master chain.

### What is the quickest way to audition a preset on the fly?

Load the preset browser, arm the host's compare or snapshot feature, and cycle presets while the transport rolls. The `-preset` flag also loads a named preset at startup, which is handy for auditioning a chain before the session is even open. Pair either approach with the copy and paste preset shortcuts to move sounds between tracks without leaving the keyboard.

## License

This plugin is released under the **Tapeflow License** — a permissive, open-to-all agreement that keeps the creative current flowing. You can use Softube Tape on any number of personal or commercial, print its saturation to as many stems as your workflow demands, and share the resulting mixes, masters, and renders without restriction. The tape moves freely through your signal chain.

What the license asks in return is simple: keep the plugin's identity intact. Redistribution of the plugin binary itself, whether bundled into a template, a sample pack, or a friend's DAW, requires the same Tapeflow terms to travel alongside it. You may modify the preset files and engine parameters the plugin exposes for your own, but redistributing altered engine binaries is not covered — those enhancements belong in your private workflow, not in a shared build.

For teams, the license scales with your, not your headcount: a single licensed seat covers one workstation, and a shared facility license covers every in the room. Attribution is appreciated but never demanded — a line in your liner notes is plenty.

The engine binaries, impulse sets, and factory presets ship under the Tapeflow License, while the CLI helper and tray service carry the same terms so your offline renders and preset exports stay frictionless. In short: press record, shape the signal, ship the session — the license stays out of your way and lets the tape run.