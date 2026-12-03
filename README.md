# Al-Aqmar Tinwala — Portfolio

> AI engineer and full-stack developer, shipping in public.

A single-page, self-contained portfolio: one flagship model, a short shelf of the best shipped work, and zero data retention. No build step — open `index.html` directly, or serve it statically.

## What's here

- **`index.html`** — the entire site. Self-contained HTML with layered custom CSS (glacial light & night modes with ice blue, acid yellow, and plant mint accents) and vanilla JS for theme overriding, accessible tabs, copy buttons, mobile drawer, and scroll-reveal. No frameworks, no build step, no tracking, no analytics.

## The flagship model

**Solace-2.5-2B** — a commercial-safe conversational companion, post-trained from Qwen3.5-2B.

- **Base:** `Qwen/Qwen3.5-2B`, 1.88B parameters, 3.76 GB in bfloat16 (also ships as GGUF: Q4_K_M, Q5_K_M, Q8_0).
- **Training:** three stages on a single Colab Tesla T4 — empathetic SFT, contrastive DPO (with NLL regularization), long-context & identity training.
- **Results:** 24/24 on a behavioral & safety suite (up from 17/24 in the prior release), empathetic-dialogue perplexity down 19.4% (18.79 → 15.15).
- **Licensing:** Apache-2.0 weights, trained only on commercial-permissive (MIT / Apache-2.0 / CC-BY-4.0) data.
- **Links:** [Hugging Face weights](https://huggingface.co/proman007/Solace-2.5-2B) · [GitHub code & docs](https://github.com/alakmar344/Solace-2.5-2B)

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
