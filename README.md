# Al-Aqmar Tinwala — Portfolio

> AI engineer and full-stack developer, shipping in public.

A single-page, self-contained portfolio: one flagship model, a short shelf of the best shipped work, two books, and zero data retention. No build step — open `index.html` directly, or serve it statically.

## What's here

- **`index.html`** — the entire site. Tailwind (CDN) for layout, a few lines of vanilla JS for the theme toggle, mobile menu, and scroll-reveal. No frameworks, no tracking, no analytics.

## The flagship model

**Solace-2B** — a commercial-safe, long-context conversational companion.

- **Base:** `Qwen/Qwen3.5-2B` → `Qwen3_5ForCausalLM`, 1.88B parameters, ~3.76 GB in bfloat16.
- **Training:** three stages on a single Colab Tesla T4 — commercial SFT, anti-cold/anti-bug DPO (100% preference accuracy), long-context polish (24,576-token rolling memory, 262,144 native context).
- **Licensing:** Apache-2.0 weights, trained only on Apache-2.0 / MIT / CC-BY-4.0 data.
- **Links:** [Hugging Face weights](https://huggingface.co/proman007/Solace-2B) · [GitHub code & docs](https://github.com/alakmar344/Solace-2B)

## Projects on the shelf

1. **youAI-2B** — a transformer built from raw tensor math, grown into an LLM training toolkit.
2. **breeze-framework** — a one-file, zero-dependency reactive web framework.
3. **RealLearn AI** — adaptive learning with a quiz gate and spaced repetition, in 63 languages.
4. **गति — Gati** — bilingual (EN/HI) voice assistant for Indian vehicle services.
5. **π — Pi** — an interactive atoms-and-molecules museum, 60fps, no WebGL.
6. **vinecraft** — an offline voxel sandbox in the browser.

Older or superseded projects are left on GitHub rather than kept on the front page.

## Public accounts

- GitHub: [@alakmar344](https://github.com/alakmar344)
- LinkedIn: [Al-Aqmar Teenwala](https://www.linkedin.com/in/alakmar-teenwala-054067393)
- Instagram: [@its_alakmar7](https://instagram.com/its_alakmar7)
