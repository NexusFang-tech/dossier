<div align="center">

<a href="https://nexusfang-tech.github.io/dossier/"><img src="og.png" alt="Dossier: how traceable is your browser?" width="100%"></a>

# Dossier

**Open it and watch a case file about you build itself, using only what your browser hands to every website you visit.**

[**▶ Try it live**](https://nexusfang-tech.github.io/dossier/) · [How it works](#how-it-works) · [Privacy](#privacy-promise) · [Contributing](#contributing)

![100% client-side](https://img.shields.io/badge/runs-100%25%20in%20your%20browser-0c1622?style=flat-square)
![No tracking](https://img.shields.io/badge/analytics-none-ff4f3f?style=flat-square)
![No third-party requests](https://img.shields.io/badge/third--party%20requests-zero-0c1622?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-0c1622?style=flat-square)

</div>

---

## What it does

Most people think "private browsing" or "I cleared my cookies" makes them anonymous. Dossier shows them, in about one second, why that isn't true.

- **Your fingerprint, literally.** Dossier hashes ~20 browser signals and uses the result to draw a unique, ridge-by-ridge fingerprint. Different browser, different print.
- **A live capture log.** Watch each signal get pulled with millisecond timestamps: GPU model, canvas hash, audio stack signature, installed fonts, battery, keyboard layout. No permission prompts appear.
- **What it guesses about you.** The unsettling part. *"Microsoft Office is installed." "You probably write code." "Night owl." "High-end graphics card."* All inferred, none asked.
- **Your traceability score.** Identifying bits per signal and the overall odds ("about 1 in 3 billion"), based on published fingerprinting research.
- **It's watching right now.** Live counters for pointer travel, clicks, scroll depth and tab switches: the same data session-replay scripts record on real sites.
- **Fixes for *your* browser.** Specific, current steps for Chrome, Edge, Firefox, Safari, Brave and Opera, with a checklist that's remembered on your device.
- **Watch your score drop.** Dossier remembers your last score locally, so after applying fixes you can re-run and see the difference.
- **Challenge a friend.** Share a link that carries only your score and print pattern. Your friend sees both fingerprints side by side.
- **Save your card.** Export a 1080×1350 fingerprint card as a PNG, or as an **animated GIF** where the scan sweeps down, the score ticks up and the stamp slams in. GIFs autoplay on X.

<p align="center"><img src="docs/screenshot.png" alt="Dossier screenshot: capture log beside a generated fingerprint card stamped TRACEABLE" width="90%"></p>

## How it works

Everything is standard web APIs that any site can call without asking you.

| Signal | API | Why it identifies you |
|---|---|---|
| Browser + OS | `navigator.userAgent`, `userAgentData` | Version and platform split the crowd |
| Graphics card | WebGL `WEBGL_debug_renderer_info`, WebGPU adapter info | Often names your exact GPU model |
| Canvas hash | `<canvas>` → `toDataURL()` | GPU, drivers and font rendering produce tiny pixel differences |
| Audio hash | `OfflineAudioContext` + compressor | Floating-point quirks in your audio stack |
| Fonts | Text-width measurement against fallbacks | Installed apps (Office, Adobe, dev tools) add fonts |
| Screen | `screen.*`, `devicePixelRatio` | Unusual sizes and scaling are rare |
| Hardware | `hardwareConcurrency`, `deviceMemory`, `maxTouchPoints` | Narrows device class |
| Locale | `Intl` time zone, `navigator.languages` | Region and language mix |
| Keyboard | `navigator.keyboard.getLayoutMap()` | Non-QWERTY layouts point to a country |
| Voices | `speechSynthesis.getVoices()` | Voice packs vary by OS and language |
| Preferences | `matchMedia` (dark mode, reduced motion, contrast) | Accessibility settings are rare |
| Privacy toggles | DNT, Global Privacy Control, ad-blocker bait | Ironically, privacy settings make you rarer |

**The score.** Each signal gets an approximate entropy value (bits) drawn from published studies: EFF's Panopticlick (Eckersley, 2010) and AmIUnique (Laperdrix et al., 2016). Because signals overlap, the raw total is discounted by 40%. It's an honest estimate, not a lab measurement: the real number depends on who else visits a given site.

**The fingerprint drawing.** The signal hash seeds a deterministic PRNG that shapes ~44 concentric ridges: pattern type (whorl or loop), core position, ridge waviness and ridge breaks. Same browser, same print.

## Privacy promise

- **No backend.** Dossier is a static page with no external scripts, fonts or analytics. It never sends your data anywhere. Read the source: there's no `fetch`, no third-party requests, no cookies.
- **Your IP isn't collected.** With no backend, Dossier's code never sees your IP address. (GitHub Pages, which serves the file, sees it like any web host does.) Most sites log it, and the page explains why that matters.
- **Shares are minimal.** Challenge links and posts carry only your score (one number) and a 32-bit print seed. None of the raw details are shared.
- **Local storage only.** Your checklist ticks and score history stay in your browser's `localStorage`. Clear site data to wipe them.

## Run it yourself

```bash
git clone https://github.com/NexusFang-tech/dossier.git
cd dossier
python3 -m http.server 8080   # or just open index.html
```

No build step. One page, plus a vendored GIF encoder.

## Contributing

Ideas and pull requests are welcome, especially:

- **New signals** with a short "why it matters" line and a sourced entropy estimate
- **Browser fixes** that are out of date, or fixes for browsers not covered yet
- **Translations** of the interface
- **Better entropy data** from recent fingerprinting research

Please keep Dossier dependency-free and 100% client-side.

## Credits

Built by **Matt Keith** ([@NexusFang-tech](https://github.com/NexusFang-tech)) as part of a growing collection of practical, free security tools. Animated cards are encoded with [gifenc](https://github.com/mattdesl/gifenc) by Matt DesLauriers (MIT), vendored in `vendor/` and loaded only when you ask for a GIF. Inspired by the EFF's [Cover Your Tracks](https://coveryourtracks.eff.org/) and [AmIUnique](https://amiunique.org/).

If Dossier made you rethink your browser settings, a ⭐ helps other people find it.

## License

[MIT](LICENSE)
