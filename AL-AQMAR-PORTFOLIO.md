# Al-Aqmar Tinwala — Lunar Observatory ✦ Heart First

> **AI Architect | Full-Stack Developer | Published Author ×2 | LLM Trainer | Privacy Advocate | Rust Enthusiast | Heart-First Builder**

qumar — "Al-Aqmar" means The Moon ✨

---

## About

Al-Aqmar Tinwala is an AI Architect crafting high-performance intelligence with a soul. Every line of code is guided by one principle: **Heart First.** Technology should serve people with dignity, not extract value from them.

**"I'm just getting started."**

---

## Stats at a Glance

| Metric | Value |
|---|---|
| Flagship Model | Solace-2B — 1.88B params, Apache-2.0 |
| Active Users | 3,000+ |
| Curated Live Products | 5 |
| Curated Open-Source Gems | 8 |
| Publications | 2 |
| Bytes Retained | 0 |

---

## Core Principles

### ✨ Heart First
Technology for genuine impact.

### 🔒 Privacy-First
Zero-retention by design.

### 🧪 Curiosity-First
Build for wonder — atoms, molecules, motion.

---

## 🌟 Flagship Model

### Solace-2B — *The Brightest Body*
A commercial-safe, long-context, human-centered conversational companion. The standard assistant has grown colder, louder and more transactional; Solace-2B was fine-tuned to be warm without ever flattening a feeling into a checklist.
- **Base:** `Qwen/Qwen3.5-2B` → `Qwen3_5ForCausalLM` — 1,881,825,088 text parameters, ~3.76 GB bfloat16, 321 merged tensors
- **Context:** 262,144 native positions · 24,576-token rolling conversation memory · `max_new_tokens=768`
- **Licence:** Apache-2.0 weights *and* data — every `CC-BY-NC` corpus (ESConv included) removed
- **Hardware:** one Google Colab Tesla T4 — 10.41 GB peak VRAM @ 1,024 tokens, 13.44 GB @ 1,536
- **Weights:** [huggingface.co/proman007/Solace-2B](https://huggingface.co/proman007/Solace-2B)
- **Code & docs:** [github.com/alakmar344/Solace-2B](https://github.com/alakmar344/Solace-2B)

**Three stages, one T4**

| Stage | Objective | Result |
|---|---|---|
| 01 · Commercial SFT | 1,720 train / 80 val windows, LoRA r=32 α=64, lr 1.2e-4, 152 steps | `val_loss` **2.1706 → 1.2101** |
| 02 · Anti-cold DPO | 639 train / 44 val preference pairs, β=0.08, NLL 0.05, 80 steps | `val_dpo_loss` **0.7517 → 0.0610** · `pref_acc` **100%** · margin **+140.50** |
| 03 · Long-context polish | 597 train / 40 val windows (max 1,536), LoRA r=16 α=32, 58 steps | `val_loss` **1.2079 → 1.0587** |

**Licensed to ship**

| Source | Licence | Rows |
|---|---|---|
| `Qwen/Qwen3.5-2B` — base | Apache-2.0 | 1.88B params |
| `ShenLab/MentalChat16K` | MIT | 12,463 |
| `Estwld/empathetic_dialogues_llm` | Apache-2.0 | 7,846 |
| `vnovaai/VNOVA_AI_EMOTIONAL_SUPPORT_DATASET_V1` | CC-BY-4.0 | 117 |
| `HuggingFaceTB/smoltalk` | Apache-2.0 | 1,600 |
| Curated anti-bug & memory anchors | Apache-2.0 | original |

**Bugs fixed vs. the base model** — EOS running past `<|im_end|>` · hallucinated greetings · false-positive `988` alerts on everyday idioms · missing crisis escalation · no multi-turn memory. Now: clean stop tokens, natural greetings, no false alarms, immediate `988` when it matters, and it recalls "Milo", "Toronto" and Friday's critique eight turns later.

> **Not medical care.** Solace-2B is a non-clinical wellness and reflection companion — not a therapist, and never a substitute for diagnosis, medication or emergency care. Production deployments should pair generation with a deterministic crisis-detection classifier. At 3.76 GB it runs on a consumer GPU, so private reflections never leave your machine.

---

## Curated Live Products

### 🤖 eSAMz AI — *Deprecated*
A 128k-context privacy-first assistant on a Rust router with web search and consent tiers. Three thousand daily users, zero data retention.
- **Tech:** Rust, Sarvam 105b, Next.js
- **Launch:** [esamz.info](https://esamz.info)

### 🎓 RealLearn AI — *Adaptive Learning*
One question becomes a three-stage journey: grounded explanation, quiz gate, and on-device SM-2 spaced repetition.
- **Tech:** Next.js 16, Groq, Serper, local-first
- **Launch:** [reallearn-info.vercel.app](https://reallearn-info.vercel.app)

### 🧪 π — Pi — *Interactive Science*
A playful, visual science playground. Atoms and molecules come alive — explore covalent bonds, electron shells, and molecular geometry at buttery-smooth 60fps.
- **Tech:** Three.js, WebGL, EdTech, Chemistry
- **Launch:** [science-project-pi.vercel.app](https://science-project-pi.vercel.app)

### 🛺 गति — Gati — *Indian Mobility, Reimagined*
गति means motion. A reimagined Indian mobility service blending autos, metros, buses, and last-mile bikes into one seamless, hyperlocal journey planner with live ETAs and bilingual voice intent.
- **Tech:** TypeScript, Maps, Whisper, Voice AI
- **Launch:** [gati-rho.vercel.app](https://gati-rho.vercel.app)

### 🎨 Fit The Color — *Design QA*
Advanced color compatibility engine. OKLCH distance, WCAG AAA checks, and harmonic palettes for designers who care about math.
- **Tech:** Next.js 15, Color science, Accessibility
- **Launch:** [fit-the-color-info.vercel.app](https://fit-the-color-info.vercel.app)

---

## Curated Git Gems

### 🌟 Solace-2B — *The Brightest Body*
A 1.88B conversational companion, fine-tuned from Qwen3.5-2B in three stages on a single Tesla T4. Apache-2.0, commercially clean, and locally runnable.
- **Source:** [huggingface.co/proman007/Solace-2B](https://huggingface.co/proman007/Solace-2B) · [github.com/alakmar344/Solace-2B](https://github.com/alakmar344/Solace-2B)

### 💎 youAI-2B — *Crown Jewel · 90 Carats*
A pip-installable toolkit for training and serving a two-billion-parameter transformer — written from raw tensor math.
- **Source:** [github.com/alakmar344/youAI-2B-From-Scratch-Transformer-Implementation](https://github.com/alakmar344/youAI-2B-From-Scratch-Transformer-Implementation)

### 🌬️ breeze-framework — *Uncut*
A lightweight, breathable web framework still being set into type.
- **Source:** [github.com/alakmar344/breeze-framework](https://github.com/alakmar344/breeze-framework)

### 🛺 gati — *87 Carats*
Fourteen-thousand lines of TypeScript, bilingual voice routing across four transit modes.
- **Source:** [github.com/alakmar344/gati](https://github.com/alakmar344/gati)

### ⛏️ vinecraft — *82 Carats*
Infinite voxel world in the browser: procedural terrain, ambient occlusion, ten biomes.
- **Source:** [github.com/alakmar344/vinecraft](https://github.com/alakmar344/vinecraft)

### 🧪 science-project — *82 Carats*
The 60fps chemistry renderer behind π, tuned for GPU-less Chromebooks.
- **Source:** [github.com/alakmar344/science-project](https://github.com/alakmar344/science-project)

### 🔐 esamz.a — *81 Carats*
Consent as an API surface: explicit acceptance, one-call revocation, and a proxy so clients never touch the model.
- **Source:** [github.com/alakmar344/esamz.a](https://github.com/alakmar344/esamz.a)

### 📱 Not-a-thing launcher — *84 Carats*
A Nothing OS–inspired Android launcher: monochrome, dot-matrix, red only when it matters.
- **Source:** [github.com/alakmar344/Not-a-thing-launcher](https://github.com/alakmar344/Not-a-thing-launcher)

---

## Publications (The Library)

### 📘 The AI Mastery Handbook — *Bestseller*
Claude, Gemini, Llama, ChatGPT explained. AI history, LLM mechanics, and prompt engineering.
- **Available on:** [Amazon KDP](https://www.amazon.com/dp/B0GX2N6WTT)

### 📗 30 Days Mastering Claude Code — *New Release*
Thirty days inside agentic development: subagents, terminal workflows, and the habits of shipping real products.
- **Available on:** [Amazon KDP](https://www.amazon.com/dp/B0GY1F3573)

---

## Tech Stack & Highlights

- **Languages & Frameworks:** Rust, Next.js, TypeScript, Vanilla JS, HTML5/CSS3, WebGL
- **AI & ML:** Qwen3.5-2B, Sarvam 105b, Groq, Gemini, On-Device LLMs, LoRA, DPO, SFT
- **Specialties:** Privacy-First Architecture, LLM Fine-Tuning, Voice AI, Real-time Systems, EdTech, Interactive Science, Mobility
- **Platforms:** Hugging Face, Vercel, Web

---

## Contact & Connect

- 💻 **GitHub:** [github.com/alakmar344](https://github.com/alakmar344)
- 💼 **LinkedIn:** [Al-Aqmar Teenwala](https://www.linkedin.com/in/alakmar-teenwala-054067393)
- 📸 **Instagram:** [@its_alakmar7](https://instagram.com/its_alakmar7)

---

*© 2026 Al-Aqmar Tinwala · Crafted with ♥ and Purpose · Privacy-first, heart-first*

*P.S. — Code can love you back. ♡*
