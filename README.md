# The Al-Aqmar Gazette — Portfolio

> Heart-first AI architecture, shipped in public.

A privacy-first portfolio presented as a walk through a **Lunar Observatory** — *Al-Aqmar* means *the moon*. One flagship model, five curated live products, eight open-source gems, two books, and zero data retention. Built to be explored, not tracked.

## The experience — a visit to the observatory

- **Liquid glass** — every panel is a sheet of clear, untinted glass: lit top edge, bright bevelled rim, and a soft specular highlight that follows your pointer. In Chromium, the nav and pills also refract what's behind them through an SVG displacement filter.
- **Lightweight by design** — stars are painted once and moved by the GPU, panels don't blur their backdrop, and decorative animations pause when off-screen, so the page sits nearly idle when you're not interacting.
- **The eyepiece** — tonight's actual moon phase, rendered pixel-by-pixel on your device behind a glass lens, ringed by slowly orbiting type. Drag (or use ←/→) to scrub the lunar cycle.
- **The sky** — twinkling stars with gentle parallax, the occasional shooting star, and a slow-drifting moonlit aura.
- **The horizon** — the observatory on its hill, telescope poking out of the slit.
- **Room Zero · Solace-2B** — the brightest body on the page: a dark, luminous band devoted to the flagship model — training pipeline, licensing audit, verified bug fixes, architecture and a copy-paste quickstart.
- **Room I · Observation log** — pinned horizontal reel of five "photographic plates" (products) with animated art. eSAMz AI is shown as a powered-down, *Deprecated* plate.
- **Room II · Star catalogue** — open-source gems as catalogued stars (AQ-000…) with generated constellations and magnitude gauges.
- **Field notes** — a manifesto that lights up word by word as you scroll.
- **Room III · The archive** — 3D books that turn toward you on hover.
- **Room IV · Control room** — a terminal: `help`, `whoami`, `solace`, `observe`, `moon`, `privacy`, `sudo hire-me`…
- **Room V · Transmission** — a radio dish broadcasting on open channels.
- Minimal copy by design — the details live in the terminal for those who look.
- Respects `prefers-reduced-motion`, keyboard accessible, native scroll-snap on mobile.

## What's here

- **`index.html`** — The hand-built, self-hosted portfolio site.
- **`assets/`** — Self-hosted fonts, styles, and a dependency-free vanilla JS interaction layer (no third-party requests).
- **`AL-AQMAR-PORTFOLIO.md`** — A plain-text edition of the portfolio for easy reading.
- **`AL-AQMAR-PORTFOLIO.pdf`** — A printable edition of the portfolio.

## The flagship model

**Solace-2B** — a commercial-safe, long-context, human-centered conversational companion.

- **Base:** `Qwen/Qwen3.5-2B` → `Qwen3_5ForCausalLM`, 1.88B text parameters, ~3.76 GB in bfloat16.
- **Training:** three stages on a single Colab Tesla T4 — commercial SFT (val loss 2.1706 → 1.2101), anti-cold/anti-bug DPO (dpo loss 0.7517 → 0.0610, preference accuracy 100%), long-context polish (val loss 1.2079 → 1.0587).
- **Context:** 262,144 native positions, 24,576-token rolling conversation memory, `max_new_tokens=768`.
- **Licensing:** Apache-2.0 weights, and every dataset is Apache-2.0 / MIT / CC-BY-4.0 — every `CC-BY-NC` corpus (ESConv included) was removed.
- **Links:** [Hugging Face weights](https://huggingface.co/proman007/Solace-2B) · [GitHub code & docs](https://github.com/alakmar344/Solace-2B)

## Curated works

1. **RealLearn AI** — One question becomes mastery across 63 languages.
2. **π — Pi** — Atoms, molecules, and geometry at 60fps.
3. **गति — Gati** — Hyperlocal Indian mobility with live ETAs and voice intent.
4. **Fit The Color** — OKLCH distance, WCAG AAA checks, and harmonic palettes.
5. **eSAMz AI** — *Deprecated.* 128k-context privacy-first assistant on a Rust router.

## Curated git gems

1. **Solace-2B** — A 1.88B conversational companion, Apache-2.0, fine-tuned in three stages.
2. **youAI-2B** — Two-billion-parameter transformer from raw tensor math.
3. **breeze-framework** — One-file, zero-dependency reactive web framework with signals, SSR and Web Components.
4. **gati** — Intent-first Indian mobility OS with bilingual voice commands.
5. **vinecraft** — Infinite, offline voxel sandbox in the browser.
6. **science-project** — ATOMVERSE, the 60fps atoms & molecules museum behind π.
7. **esamz.a** — The consent-first Next.js PWA behind eSAMz AI.
8. **Not-a-thing launcher** — A Nothing OS–inspired Android launcher in Kotlin.

## Public accounts

- GitHub: [@alakmar344](https://github.com/alakmar344)
- LinkedIn: [Al-Aqmar Teenwala](https://www.linkedin.com/in/alakmar-teenwala-054067393)
- Instagram: [@its_alakmar7](https://instagram.com/its_alakmar7)

---

*Privacy-first, heart-first.*
