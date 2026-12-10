# Free Local AI Models for Motion Design

A free, locally-runnable AI stack for a motion designer's end-to-end workflow — no subscriptions, everything runs on your own PC.

Built for motion designers who also design social media posts, covering B2B brand films and social content:

**Idea → Story → Voice → Storyboard → Final Output**

> **Last updated: 10 December 2026 (weekly update #6).** What's new: **Qwen4-35B-A3B open weights are here** (4 Dec, Apache 2.0 — first open Qwen4, 35B MoE / 3B active + 20B n-gram table, 1M context; Ollama default tag is 36–37 GB so it is a 32 GB+ top-end option, NOT a plain 24 GB pick — Qwen3-14B stays #1); **Ideogram 4.6 Dev** (9 Dec, open weights, precise editing + typography, quantized fits one 24 GB GPU — ⚠️ Non-Commercial licence, commercial free only under US$1M annual revenue incl. client/employer); **Vachik Bhava Indic 82M** (30 Nov, missed in update #5 — seventh Bengali TTS candidate, 42 MB CPU model, Bengali female+male voices, ⚠️ weights CC BY-SA 4.0 share-alike); ComfyUI 0.48.0 (9 Dec — native Ideogram 4.6 / FastPAN2 / BiRefNet v2, Spark attention NVIDIA+AMD, MiniMax H3 lower peak VRAM); Ollama 0.40.21 (4 Dec, Qwen4 support) / llama.cpp v1.1.1 (4 Dec) / LM Studio 0.4.31 (9 Dec); FLUX 3.1 Image (3 Dec) and HappyWan (7 Dec) are API-only — no open weights, FLUX 3 [klein] and Wan 2.2 remain the local picks; pi-H3 1.5 (2 Dec). No #1 pick changed. Previous update (3 Dec 2026): ComfyUI 0.47.0/0.47.1 (2 Dec); Ming-Image-0.2-Design (26 Nov, MIT, #1 open-weight image model, 80 GB validated); h3-ncnn-vulkan (1 Dec, MiniMax H3 on any Vulkan GPU); Kandinsky ImageSR 2.0 + Video SR 2.0 (24–26 Nov, MIT); THREE new Bengali TTS candidates — Libra-TTS (19 Nov, Apache 2.0), Indic-Speak (Sep 2026, licence-flagged), IndicF5 (Mar 2025, MIT); Nemotron-Labs-Image warning (NON-commercial); Ollama 0.40.19, llama.cpp v1.1.0.

## 🌐 The Guide

Open **`index.html`** in this repo for the full interactive guide — including RAM (8/16/32/64 GB) and VRAM (8/12/16/24 GB) tier selectors that show exactly which models will run on your hardware.

The full market research behind the guide is in **[RESEARCH.md](RESEARCH.md)**.

## The $0 Local Stack

**Install order:** Pinokio (1-click installer) → LM Studio (for LLMs) → ComfyUI (for image & video)

| Stage | #1 Free Local Pick | Licence | Hardware |
|---|---|---|---|
| 1. Content idea + Story / Script | **Qwen3-14B** (LM Studio / Ollama); 24 GB step-up: **Qwen3.8-27B**; 24 GB alternatives: **Muse Glimmer 30B** (best permissive creative-writing score), **Qwen3.6-35B-A3B** (fastest MoE); Mac 32 GB+ alternative: **Inkling 2 Mini** (20 Nov, Apache 2.0); top-end 32 GB+ option: **Qwen4-35B-A3B** (NEW 4 Dec, Apache 2.0, first open Qwen4 — Ollama tag 36–37 GB, not a plain 24 GB pick) | Apache 2.0 ✅ commercial | 12–16 GB VRAM (Q4); Qwen3-8B for 5–6 GB; Qwen3.8-27B / Glimmer 30B / Qwen3.6-35B-A3B need 24 GB; Inkling 2 Mini ~20 GB on 32 GB+ Macs; Qwen4-35B-A3B 32 GB+ (LM Studio GGUF ~21.5 GB / ~22 GB RAM floor reported; community 13.4–16.6 GB quants unproven) |
| 2. Voice generation (TTS) | **Qwen3-TTS 1.7B** for cloning (Chatterbox retired 4 Nov 2026) · **Kokoro-82M** for draft VO · **Maya 2 Native** for Bengali (test first) · **ZONOS3-Mini** for Bengali on CPU (NEW 9 Nov, test first) · **indic-tiny-tts-bengali** for Bengali drafts on CPU (NEW test candidate, Oct 2026) · **Kitten TTS 2 mini** for ultra-light CPU scratch VO (NEW 19 Nov) · **Libra-TTS** for Bengali drafts on CPU (NEW 19 Nov, Apache 2.0, no cloning) · **Indic-Speak** for production-quality Bengali voices (NEW, Sep 2026 — licence-flagged, no cloning) · **IndicF5** for Bengali + zero-shot cloning (Mar 2025, MIT) · **Vachik Bhava Indic 82M** for Bengali drafts on CPU (NEW 30 Nov, 42 MB, CC BY-SA 4.0 ⚠️ share-alike) | Apache 2.0 / MIT / CC-BY-4.0 ✅; Vachik Bhava: CC BY-SA 4.0 ⚠️ (commercial allowed, share-alike); Indic-Speak: Indic Open Model License v1.0 ⚠️ (not Apache/MIT — read before client use) | Qwen3-TTS ~8 GB VRAM; Kokoro runs on CPU; Maya 2 Native ~12 GB VRAM; ZONOS3-Mini runs on CPU; indic-tiny-tts-bengali + Kitten TTS 2 mini + Libra-TTS run on CPU; Indic-Speak ~7 GB fp16 (estimate); IndicF5 ~2–4 GB VRAM (estimate); Vachik Bhava CPU, 42 MB |
| 3. Storyboard design (Image) | **Qwen-Image** (text-in-frame) + **FLUX 3 Image [klein]** (photoreal + editing) · **Z-Image Turbo** (fast) · **MiniMax H3-Image** (NEW 10 Nov, 16MP) · **MOSS-Image 4-step LoRA** (NEW 19 Nov, ~14× faster, Apache 2.0) · **Ming-Image-0.2-Design** (NEW 26 Nov, MIT, #1 open-weight image model — high-VRAM design contender, 80 GB validated) · **Kandinsky ImageSR 2.0** (24 Nov, MIT upscaler, ×1/×2/×4) · **Ideogram 4.6 Dev** (NEW 9 Dec, precise editing + typography, 24 GB quantized — ⚠️ licence below) | Qwen-Image / Z-Image / MOSS-Image / Ming-Image / Kandinsky SR: Apache 2.0 or MIT ✅; FLUX 3 [klein]: Kommunity licence — free commercial only under US$5M revenue; H3-Image: community licence — excludes US/EU/UK/South Korea, US$1M revenue line; Ideogram 4.6 Dev: Non-Commercial licence — commercial free only under US$1M annual revenue (incl. client/employer) | Qwen-Image GGUF Q4 under 12 GB; FLUX 3 [klein] int8 on 8 GB (ComfyUI 0.41+); H3-Image pruned builds on 8–16 GB with heavy RAM offloading; Ming-Image-0.2-Design validated on one 80 GB GPU (low-VRAM path unproven); Kandinsky ImageSR 2.0 BF16 7.39 GiB, GGUF Q8_0 4.24 GB, pruned 2.7B build runs on 8 GB cards; Ideogram 4.6 Dev fp8 21 GB / nf4 14 GB download, fits one 24 GB GPU |
| 4. Final output (Video) | **Wan 2.2** (ComfyUI), finish in After Effects / Premiere Pro · **pi-H3 1.5** (2 Dec; 1.0 was 21 Nov) as a 2/4-step MiniMax H3 speed option — same community licence, excludes US/EU/UK/South Korea · **h3-ncnn-vulkan** (NEW 1 Dec) as a MiniMax H3 runner on any Vulkan GPU (AMD/Intel/Apple/NVIDIA, no CUDA) — same community licence · **Kandinsky VSR 2.0** (NEW 26 Nov, MIT) as a video-upscaler option alongside RelayVSR | Apache 2.0 ✅ (Wan 2.2); pi-H3 / h3-ncnn-vulkan inherit the MiniMax H3 community licence ⚠️; Kandinsky VSR 2.0 MIT ✅ | TI2V-5B ~8 GB with offload; A14B FP8 on 24 GB; pi-H3 ~24–32 GB; h3-ncnn-vulkan planning budgets from ~1.4 GB VRAM for small 640×352 clips (but ~128 GB model download) |
| 5. Social media posts | **Figma** template system + ComfyUI images | — | Bangla type set as real text in Figma/Photoshop |

**Hardware sweet spot:** 24 GB NVIDIA GPU (RTX 3090 / 4090) + 32–64 GB RAM runs every #1 pick above. An 8 GB card still runs Qwen3-8B, Kokoro/Piper, FLUX 3 [klein] int8 / FLUX schnell / SDXL / Qwen-Image GGUF, and Wan 2.2 TI2V-5B (offloaded, slower).

## ⚠️ Read This Before Client Work

**Licence traps — \"free\" but NOT commercial:**
- **F5-TTS** weights — CC-BY-NC-4.0 (code is MIT, weights are not)
- **XTTS-v2** — Coqui Public Model Licence; Coqui shut down in Jan 2024, licence cannot be bought
- **Fish Speech / Fish Audio S1 / S2** open weights — CC-BY-NC-SA-4.0 (commercial use = paid Fish Audio API)
- **Fish Audio Drama 3** — Fish Audio Community License: free commercial only below US$500,000 annual revenue; no hosted service without a separate licence
- **FLUX.1 [dev]** weights — non-commercial (use FLUX.1 [schnell] for client work)
- **Qwen-Image-2.1** — Qwen Research License, NON-commercial (use Qwen-Image 20B / Qwen-Image-2512 for client work)
- **FLUX 3 Image [klein]** — Kommunity License: free commercial use only under US$5M annual revenue
- **Qwen3.8-Max / Qwen3.8-Flash-Next** — custom Qwen licences, not Apache 2.0 (only Qwen3.8-27B is Apache 2.0)
- **FLUX.2 [klein] 9B / FLUX.2 [dev]** — non-commercial (only the 4B klein is Apache 2.0)
- **MiniMax H3-Image / H3 video (and pi-H3, h3-ncnn-vulkan)** — MiniMax Community License: no rights in the US, EU, UK or South Korea (Bangladesh is covered); written authorisation above US$1M annual revenue for H3-Image, US$20M for H3 video; pi-H3 and h3-ncnn-vulkan inherit the same licence
- **NVIDIA Nemotron-Labs-Image-30B-A3B** — NVIDIA License: NON-commercial, research/evaluation only (Section 3.3, derivatives included) — do NOT use for client work despite "open weights" headlines
- **Ideogram 4.6 Dev** — Ideogram 4.6 Non-Commercial Model Agreement: commercial use free ONLY under US$1M total annual revenue including affiliates — and if you build for an employer/client, THEIR revenue must also be under $1M; API/hosted service needs a separate agreement; code is Apache-2.0, weights are not; weights gated on Hugging Face
- **Vachik Bhava Indic 82M** — weights CC BY-SA 4.0: commercial use allowed but share-alike obligations apply (not Apache/MIT-clean); inference code MIT
- **BanglaBox** (Oct 2026, Bangla voice cloning) — MIT/CC BY tags conflict with its paper's research-only speaker-consent statement; do NOT use for client work until resolved
- **MedGemma 2** (3 Dec, Gemma-4-based health model) — NOT Apache 2.0 like Gemma 4 core; gated HAI-DEF terms
- **Indic-Speak** — Indic Open Model License v1.0 (NOT Apache/MIT): attribution "Built with Indic-Speak from Bodhan AI / AI4Bharat" required, derivatives under the same licence, written sign-off before offering it as an API to others; above 500M monthly users or $250M revenue needs a separate deal

**Retired, not re-licensed:** **Chatterbox** (Resemble AI) — MIT licence unchanged, but retired 4 Nov 2026: unmaintained archive, no fixes coming. Qwen3-TTS 1.7B is the maintained cloning pick now; keep Chatterbox only if it is already installed, and pin the code.

**Bengali (Bangla) reality check:** There are now SEVEN local Bengali TTS candidates — **Maya 2 Native** (25 Oct 2026, Apache 2.0): Bengali among 12 languages, 20 voices, voice cloning from 3–10 s, needs ~12 GB VRAM; **ZONOS3-Mini** (9 Nov 2026, Apache 2.0): Bengali among 43 languages, voice cloning, runs on CPU with no GPU needed; **indic-tiny-tts-bengali** (Oct 2026, CC-BY-4.0): tiny 22.5M CPU model, Bengali script only, 2 voices, 2.1% CER on FLORES-200 — a draft/timing candidate, not a final-VO model; **Libra-TTS** (19 Nov 2026, Apache 2.0): Bengali among 16 languages, 0.3B, 8 fixed voices, no cloning, runs on CPU — the new best Bengali DRAFT option, but Bengali quality is unmeasured; **Indic-Speak** (Sep 2026, Indic Open Model License v1.0 — flag it): Bengali at production quality among 22 Indian languages + English, 2 Bengali voices (Ishita, Sourav), 45 voices total, no cloning, needs Transformers v5; **IndicF5** (11 Mar 2025, MIT): Bengali among 11 languages, zero-shot cloning from a reference clip + transcript, ~1.4 GB weights — the only MIT Bengali option with cloning besides Maya/ZONOS; **Vachik Bhava Indic 82M** (30 Nov 2026, CC BY-SA 4.0 ⚠️ share-alike): Kokoro-architecture model retrained for 7 Indian languages + Indian English incl. Bengali (female + male voices), 21 voices, one 42 MB file, CPU — smallest Bengali draft candidate, Bengali quality unmeasured (author-reported scores only, no Bengali-specific score). **Test all seven on a real Bangla script before using any for final client VO** — final quality is not hands-on verified yet for any of them, and no model card says whether its Bengali is bn-BD or bn-IN dialect. Piper `bn_BD-google-medium` stays only as the CPU fallback for timing/drafts. Local LLMs: Qwen4-35B-A3B (4 Dec, Apache 2.0) is the new top-end open Qwen, but its download/memory footprint keeps it in the 32 GB+ tier for now; Qwen3.8-27B remains the 24 GB step-up and Qwen3-14B the default #1. The Qwen family still has the best local Bangla, but Qwen4/Qwen3.8 Bengali is not separately benchmarked — verify on your own scripts. Chatterbox-Bangla (MIT, Bengali cloning) got a public demo 8 Dec for try-before-install.

**Dead / changed (2025–26):** Play.ht shut down 31 Dec 2025 · Sora app/API discontinued 2026 · **Chatterbox retired 4 Nov 2026** (Resemble AI left voice AI; MIT archive, unmaintained) · **OpenAI TTS API models retire 6 Jan 2027 — do not build on them** · **Fish Audio S1 retires 31 Dec 2026** (hosted; requests then served by s2.1-pro) · **Wan 2.5 / 2.6 / 2.7 / 3.0 and HappyWan (7 Dec) are API-only — Wan 2.2 remains the latest Wan you can run locally** (re-verified 10 Dec 2026) · **Qwen-Image-3.0 still has no open weights** (checked 10 Dec 2026) · **FLUX 3.1 Image (3 Dec) is API-only, no open weights** — FLUX 3 Image [klein] remains the local FLUX · **Qwen4 open weights arrived 4 Dec 2026** (Qwen4-35B-A3B, Apache 2.0; Qwen4-Max stays API-only) · **Gemini TTS preview retirement moved 17 Nov → 18 Dec 2026** · ComfyUI 0.48.0 (9 Dec — native Ideogram 4.6 / FastPAN2 / BiRefNet v2, Spark attention NVIDIA+AMD, MiniMax H3 lower peak VRAM; ⚠️ 0.46.0 dropped DirectML, AMD/Intel-GPU Windows users stay on 0.45.x or earlier) / Ollama 0.40.21 stable (4 Dec; 0.40.22 is prerelease only) / llama.cpp v1.1.1 (4 Dec) / LM Studio 0.4.31 (9 Dec) / Pinokio 8.4.1 (24 Nov, unchanged).

## Who This Is For

Motion designers, visual designers and small studios who want a repeatable, zero-subscription AI pipeline for:
- 60-second B2B product / brand films
- Social media ads and post design at volume
- Story-first workflows: VO locked before storyboard, storyboard before animation

## Licence

MIT — see [LICENSE](LICENSE). The models listed above each carry their own licences; check the table and warnings before commercial use.

---
Researched and compiled November 2026 by [Anik Hasan](https://github.com/anikr311) — Visual & Motion Designer, Dhaka, Bangladesh.
