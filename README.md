# Al-Aqmar Tinwala — Portfolio

> AI engineer and full-stack developer, shipping in public.

A single-page, self-contained portfolio: one flagship model, a short shelf of the best shipped work, and zero data retention. No build step — open `index.html` directly, or serve it statically.

## What's here

- **`index.html`** — the entire site. Self-contained HTML with layered custom CSS (**2012 Craft Edition**: dual-theme *Studio Paper & Linen* / *Mountain Lion Linen & Carbon* skeuomorphic palette, brushed-metal masthead, Aqua glass scroll tube, physical Day/Night rocker switch, candy-striped progress bars, TextMate/Sublime mini IDE window, 5 inline Retina SVG product mockups, stitched plaques, airmail contact postcard, and dark-linen footer) and vanilla JS for theme overriding, accessible folder tabs + code tabs, OS X Quick-Look `<dialog>`, copy buttons, mobile drawer, odometer count-up, and scrollspy. No frameworks, no build step, no tracking, no analytics.
- **Wayfinding & motion** — an Aqua glass-tube progress bar and scrollspy'd segmented nav keep the single long page orientated ("where am I"), while count-up odometer dials, animated candy-striped eval bars, hover gloss sweeps, and tactile button press states make it feel alive. Everything heavier than a hover is gated behind `prefers-reduced-motion` and degrades to plain static values with no JS at all.

## The flagship model

**Solace-3-2B** — a commercial-safe, empathetic conversational companion, expanded from `openbmb/MiniCPM5-2B`.

- **Base:** `openbmb/MiniCPM5-2B`, expanded 42→43 layers via Deep Layer-43 Residual-Identity Expansion, 2.56B parameters, 5.12 GB in bfloat16 (also ships as GGUF: Q4_K_M, Q5_K_M, Q8_0).
- **Training:** three anti-forgetting stages — SFT, Batched DPO + NLL Replay, Long-Context Harmonization.
- **Results:** 40/40 on an expanded behavioral stress suite (up from 33/40 in the prior release), 18/18 on the identity matrix across full/short/empty system prompts, EQ-Bench 47.32, GSM8K accuracy up to 73.3% (from 46.7%).
- **Licensing:** Apache-2.0 weights, trained only on commercial-permissive (MIT / Apache-2.0 / CC-BY-4.0) data.
- **Links:** [Hugging Face weights](https://huggingface.co/proman007/Solace-3-2B) · [GitHub code & docs](https://github.com/alakmar344/Solace-3-2B)

## Projects on the shelf

Five, in this order on the page:

1. **RealLearn AI** — adaptive learning with a quiz gate and spaced repetition, in 63 languages.
2. **breeze-framework** — a one-file, zero-dependency reactive web framework.
3. **youAI** — a toolkit for training models, not a model itself: load, LoRA fine-tune, align with DPO/ORPO, merge, evaluate, and serve open-source models.
4. **Not-a-thing launcher** — a Nothing OS–inspired Android launcher, monochrome and zero-idle.
5. **गति — Gati** — bilingual (EN/HI) voice assistant for Indian vehicle services.

Everything else is left on GitHub rather than kept on the front page.

## Public accounts

- GitHub: [@alakmar344](https://github.com/alakmar344)
- LinkedIn: [Al-Aqmar Teenwala](https://www.linkedin.com/in/alakmar-teenwala-054067393)
- Instagram: [@its_alakmar7](https://instagram.com/its_alakmar7)
