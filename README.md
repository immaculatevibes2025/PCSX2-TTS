<p align="center"><img src=".github/tts/banner.png" alt="PCSX2-TTS: True Surround Sound" width="100%"></p>

# PCSX2-TTS (True Surround Sound)

PCSX2-TTS is a fork of [PCSX2](https://github.com/PCSX2/pcsx2), the PlayStation 2 emulator. It exists to show off surround sound that behaves more like a real PS2 connected to a home theatre receiver.

> [!IMPORTANT]
> **This fork is AI-coded.** The changes were written with Claude, an AI assistant. It is a showcase, **not meant to be merged into PCSX2**. PCSX2's contribution rules don't allow AI-generated contributions, and this fork respects that. Please don't open pull requests or issues about it on the official PCSX2 repository.
>
> This is not an official PCSX2 build and is not affiliated with the PCSX2 team. Everything else in this fork is PCSX2's work and stays under PCSX2's license. The original README is in [README.PCSX2.md](README.PCSX2.md).

**[Download the latest Windows build](../../releases/latest)** (64-bit, AVX2).

## What this fork improves

### Dolby Pro Logic II decoder
- A dedicated **Dolby Pro Logic II (5.1)** expansion mode, separate from FreeSurround. It decodes the matrixed surround that hundreds of PS2 games put into their stereo output, the way a receiver does.
- **Game, Movie and Music modes**, with autobalance, adaptive steering, a surround delay and a look-ahead peak limiter.
- **Multi-band steering** and a bass crossover to the subwoofer.
- Calibrated against recordings of real games, Star Ocean 3 among them. Surround effects stay in the rear speakers without leaking into the fronts.
- **Supported Games Only** mode: uses Pro Logic II for the roughly 500 PS2 games known to support it, and plays everything else as plain stereo without upmixing it.

### Dolby Digital 5.1 and DTS 5.1 decoding
- Real PS2 games send Dolby Digital and DTS over the optical (S/PDIF) output. PCSX2-TTS decodes those streams into discrete 5.1, as a receiver would.
- **Switches like a receiver.** It moves to Dolby Digital or DTS when a game starts sending it, and back to Pro Logic II or stereo when it stops. Examples: Dolby Digital FMVs in FFX-2, MGS2 and The Bouncer; DTS in SSX Tricky, GTA Vice City and Terminator 3.
- Handles both S/PDIF output modes PS2 games use, including the one SSX Tricky and FFX-2 use, which stock PCSX2 plays as silence.
- **Receiver behaviour:**
  - Dolby Digital dialogue normalisation.
  - Dynamic range compression setting (Off / Light / Full), off by default.
  - Low-latency start for lip-sync.
  - Silent hold for gaps, and fades on format switches to avoid clicks.
- Stereo games with Dolby Digital FMVs, such as MGS2, stay stereo during gameplay.

### Display and options
- **Audio:** item in the status bar, between Speed and Volume. It shows what's playing right now, such as Stereo, Pro Logic II, DD 5.1 or DTS 4.1.
- Optional **format notifications** (off by default), like a receiver's front-panel display.
- SPU2 **interpolation** (Gaussian, Catmull-Rom, Linear). **Catmull-Rom is the default** here. It sounds sharper and crisper, as in PCSX2 1.6. Gaussian is closer to the real chip but softer.

## Using it
1. Download the build from [Releases](../../releases/latest) and extract it.
2. Open **Settings → Audio**. Set the output to **5.1 Surround**. The expansion mode is already **True Surround Sound (Pro Logic II/DD/DTS), Supported Games Only**, which is the default. You can pick **True Surround Sound (Pro Logic II/DD/DTS)** instead to apply Pro Logic II to every game.
3. In the game's own sound options, pick **Pro Logic II / Surround**, or the **Dolby Digital / DTS** option if it has one.

## PS2 Surround Sound Test (optional download)

<p align="center"><img src=".github/tts/surround-test.png" alt="Pro Logic II Surround Test for PS2" width="80%"></p>

`surround-test.elf` is a small homebrew test program for checking surround decoding, in PCSX2-TTS or on a real PS2 with a receiver. It's in each release as a separate, optional download. Boot it like any ELF.

- **Pro Logic II tests:** each speaker on its own, in-between positions, game-style surround mixes, a circle sweep, subwoofer, ambience and dialogue tests. Each has a spoken label, and a room diagram lights up the speakers you should hear.
- **DTS 5.1 and Dolby Digital 5.1 tests:** real bitstreams, sent the way games send them: each speaker on its own, subwoofer, and dialogue with surround. There is also a Dolby Digital EX back-surround test.
- **Accuracy tests:**
  - Lip-sync, with a beep and a screen flash.
  - Level match across Pro Logic II, Dolby Digital and DTS.
  - A 10-minute Dolby Digital long-run test.

The screenshot shows the main screen of an earlier version. The current version has more tests in the list.

## Building
Build it the same way as PCSX2; see the [official build guide](https://pcsx2.net/docs/advanced/building/). The Windows build in Releases comes from this repository's GitHub Actions workflow.

## License
This fork keeps PCSX2's licensing. See [COPYING.GPLv3](COPYING.GPLv3) and the license notices in the source files. The changes made here are under the same terms.
