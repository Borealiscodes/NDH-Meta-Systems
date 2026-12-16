# 🗺️ Unified Cross-Repository Roadmap (Q4 2026 – Q1 2027)

**Author:** Borealis Serenity Hedling (`Borealiscodes` · ORCID: `0009-0004-7968-5707`)  
**Date:** December 16, 2026  
**Target Ecosystem:** `zen-acoustic-thoughtboard` · `ndh-mimeograph-engine-lite` · `ndh-mimeograph-engine` · `Witness-Substrate-Lab`  
**Upstream Lineage:** `8b-is/ayeos` (`v0.4.0`) · `8b-is/kin.8b.is` · `g8t.is` Crown #1 Capsules · `stell2026/Causa`  
**Operational Standard:** ARM64 / Termux Edge Discipline (`FP_OPS = 0` · `0 B` Cloud Egress · `Clone -> Seal -> Push -> Purge`)  
**License:** MIT (Code & Grammars) / CC-BY-4.0 (Preprints, Schemas & Roadmaps)

---

## 1. Strategic Architecture & Separation of Concerns

This roadmap coordinates four distinct repositories around a shared zero-float mathematical spine (`Q16.16` fixed-point and `RationalPq` integer ratios) while enforcing strict boundaries across storage footprints, cognitive registers, and software licenses:

| Repository | Role & Altitude Band | Storage Budget | Core Invariants | License Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **`zen-acoustic-thoughtboard`** | Contemplative spatial surface & acoustic orientation (`A0–A2` Expressive) | **`< 50 KB`** | Mute-by-default (`<= 680 Hz`), 7-Boundary reflection, zero vector databases or neural weights. | MIT / CC-BY-4.0 |
| **`ndh-mimeograph-engine-lite`** | Weightless witness custody & *Papers, Please*-style counter-bureaucracy (`A5`) | **`< 150 KB`** | `FP_OPS = 0`, `UNESTABLISHED` non-interpolation, `g8t.is` Rust/WASM Snap-Circuit. | MIT / CC-BY-4.0 |
| **`ndh-mimeograph-engine`** | Full local neural steering desk (`0.5B–8B` via loopback) | **`< 1 MB` code** + local weights | Pre-softmax `clr` steering, `SubwordPrefixTrieMasker`, Dual-Ledger firewall. | MIT / CC-BY-4.0 |
| **`Witness-Substrate-Lab`** | External air-gapped auditor & bitmask search sidecar (`Series III`) | **`< 30 KB` stdlib** | Read-only JSON ingestion, `u64` TSG bitmask filtering, $R_{\text{witness}} = 1.0$ recall gates. | MIT / CC-BY-4.0 *(CAUSA Non-Commercial 1.1 quarantined to comparator)* |

---

## 2. LLM Compression vs. Zero-Weight "Mock LLMs"

Integrating `12.80x` ternary quantization (`{-1, 0, +1}`) from `8b-is/ayeos` establishes a three-tier execution ladder so edge operators can match model weight to available tablet storage (`< 500 MB` free space) without sacrificing epistemic integrity:

| Dimension | Tier 1: Zero-Weight "Mock LLM" (`Tracery + Snap-Circuit`) | Tier 2: Ternary Compressed LLM (`ayeos` `.m8` `{-1, 0, +1}`) | Tier 3: Standard Quantized LLM (`.gguf` 4-bit) |
| :--- | :--- | :--- | :--- |
| **Storage Footprint** | **`< 150 KB` total** (WASM + ESM grammars) | **`~35 MB – 120 MB`** (`12.80x` compression on `0.5B` weights) | `400 MB – 5 GB` (risks Android `/data` sandbox lockup) |
| **Arithmetic & Drift** | **Pure `Q16.16` & `RationalPq` integer logic** (`FP_OPS = 0`) | **Integer-only ternary matvec (`{-1, 0, +1}`)** (`FP_OPS = 0`) | Floating-point / mixed-precision SIMD |
| **Hallucination & RLHF Erasure Risk** | **Zero** (cannot invent dates, dockets, or smooth over `UNESTABLISHED` gaps) | Moderate (requires `SubwordPrefixTrieMasker` + $R_{\text{witness}}$ recall gates) | High (`exp05` showed RLHF collapses statutory recall `0.4479 -> 0.0521`) |
| **Generative Expressiveness** | High combinatorial variety via seeded recursive Tracery grammars + modifiers | Constrained open-ended synthesis steered by `A5` ontology prompts | Open-ended natural language generation |
| **Target Repositories** | `zen-acoustic-thoughtboard` & `ndh-mimeograph-engine-lite` | `ndh-mimeograph-engine` + `ayeosd` (`0600` UNIX socket) | Desktop workstation `ndh-mimeograph-engine` |

### How Recursive Grammars Bridge Both Worlds
1. **Weightless Edge Synthesis:** Pairing **Tracery recursive expansion** (`#symbol.capitalize#`, `#clause#`) with **deterministic PRNG seeds** (`ayeos_g8t_snap_v2_seal` / Lehmer PRNG) and **A5 ontology tags** produces rich, replay-reproducible *Archivist* and *Samizdat* prose in `< 10 KB`.
2. **Neural Lexical Conditioning:** Feeding those exact same **A5 ontology schemas, lane glyphs, and grammar skeletons** into a `12.80x` ternary `.m8` model narrows its conditional token distribution—suppressing generic corporate disclaimers while keeping total storage under `~40 MB`.

---

## 3. Repository-by-Repository Execution Milestones

### 🌸 Milestone 1: `zen-acoustic-thoughtboard` (`v0.1.0` $\to$ `v0.2.0`)
*Addresses empirical findings from `Preprint-01-v01-Audit-And-Accessibility-Roadmap.md` (`baseline.jpg` & `Hello-world.jpg`).*
* **🪟 Split-Screen Audit Mode:** Pin the HTML5 constellation `<canvas>` beside the scrollable card stream when **7-Boundary Audit: On** is toggled so tagging cards never pushes the spatial map off-screen on mobile tablets.
* **📊 Overall Thread & Boundary Tracker:** Add a live aggregate bar displaying counts across all **7 Boundaries** (*Ontological, Pedagogical, Epistemic, Ethical, Mathematical, Computational, Zen*) and **9 *Rasas***, with click-to-filter highlighting.
* **🖼️ Interactive Guide Canvases:** Add a 3-tab switcher to the `<canvas>` viewport (**Constellation View**, **Spatial Altitude & Membrane Map**, and **7-Boundary & *Navarasa* Lattice**).
* **♿ Keyboard & Screen-Reader Canvas Parity:** Mirror canvas nodes as focusable DOM shadow controls (`Tab` / `Enter` / `Arrow` navigation) paired with `aria-live="polite"` narration and Unicode Braille indicators (`U+2800`–`U+28FF`).
* **🎵 `RationalPq` Sub-`680 Hz` Tuning (`ayeos` Alignment):** Replace decimal frequencies with exact rational Just Intonation ratios ($1:1, 9:8, 5:4, 3:2, 5:3, 2:1$) scaled cleanly inside `[130.81 Hz, 659.25 Hz]` so *Śānta* resolves as a pure consonant fifth without clipping against the `680 Hz` safety ceiling.

---

### 🔍 Milestone 2: `Witness-Substrate-Lab` (`Series III` External Sidecar)
*Implements `Preprint-17-External-Search-Annotation-Architecture.md` without bloating the thought board.*
* **🏷️ Packed `u64` TSG Bitmask Search (`tools/tsg_bitmask_search.py`):** Zero-dependency Python 3.10+ stdlib CLI that encodes `Tonal Spiral Geometry` descriptors (`spiral_stage`, `tonal_band`, `modality_key`, `spiral_derivative`, `cluster`) into a single `64-bit` unsigned integer per tile for $O(N)$ bitwise filtering over exported `thoughtboard-*.json` snapshots.
* **📐 Calibrated `CAUSA` Congruence (`tools/causa_clr_bridge.py`):** Patch `expression_congruence` with pre-comparison `[-1, 1]` z-score normalization ($\tilde{z}_d = \operatorname{clip}((\text{clr}(z)_d - \mu_d)/(3\sigma_d), -1, 1)$) to eliminate the `0.0000–0.0485` saturation observed in `exp04`.
* **🛑 Multi-Token Statutory Recall Gate ($R_{\text{witness}}$):** Upgrade single-token greedy counters to multi-token phrase/citation tries that halt neural-assisted retrieval with `[UNESTABLISHED: <missing_anchor>]` whenever $|E_{\text{out}} \setminus E_{\text{src}}| > 0$.

---

### 🖨️ Milestone 3: `ndh-mimeograph-engine-lite` (`v0.1.0` $\to$ `v0.2.0`)
*Upgrades the `< 150 KB` Rust/WASM Snap-Circuit from 24 static clauses to interactive counter-bureaucracy gameplay.*
* **🧬 Seeded Recursive Tracery Expander:** Port `board-grammar.js` into `src/deterministic_bridge.js` driven by `ayeos_g8t_snap_v2_seal` (`ba6de339368b`) to generate dynamic *Archivist* and *Samizdat* outputs with zero floating-point operations.
* **🛂 *Papers, Please*-Style Multi-Day Campaign Engine (`src/campaign_rules.js`):** Introduce shifting statutory directives across turns (`DIR-402`, `DIR-409`, retroactive citizenship/consular rules) paired with click-to-link visual `BIND` discrepancy edges ($H^1 \neq 0$).
* **🦀 WASM Compilation (`wasm32-unknown-unknown`):** Compile `crates/mimeograph-lite` (`#![no_std]`, `#![forbid(unsafe_code)]`) into a `< 15 KB` `.wasm` module loaded directly by `index.html`, plus optional `tsg_match_u64` bitmask filtering.

---

### ⚙️ Milestone 4: `ndh-mimeograph-engine` (`Phase 2` Neural & Ternary Bridge)
*Connects full-weight local steering to `12.80x` compressed ternary capsules.*
* **📦 `ayeos` Ternary `.m8` Capsule Adapter:** Add a loopback adapter in `src/llm_bridge.js` supporting `ayeosd` (`0600` UNIX domain socket `unix:/tmp/ayeosd.sock`) alongside `127.0.0.1:8080` so `12.80x` compressed `0.5B` ternary models can run on mid-storage edge nodes.
* **🔒 Multi-Token Prefix-Trie Constrained Decoding (`BM-LLM-01`):** Replace single-token `logit_bias` approximations with stateful `SubwordPrefixTrieMasker` masking (`-∞` pre-softmax suppression) and `A5` ontology conditioning tags.

---

## 4. Phased Implementation Sequence

1. **Sprint 1 (Immediate):** Upgrade `zen-acoustic-thoughtboard` to **`v0.2.0`** (Split-Screen Audit Mode, Overall Thread Tracker, Guide Canvases, Keyboard Shadow DOM, and `RationalPq` tuning).
2. **Sprint 2:** Implement **`tools/tsg_bitmask_search.py`** and the **`causa_clr_bridge.py` `[-1, 1]` normalization patch** in `Witness-Substrate-Lab`, testing directly against exported `thoughtboard-*.json` snapshots.
3. **Sprint 3:** Port the **seeded recursive Tracery grammar** and **multi-day shifting rulebook** into `ndh-mimeograph-engine-lite` (`v0.2.0`) and compile the `< 15 KB` `.wasm` target.
4. **Sprint 4:** Wire the **`ayeosd` ternary `.m8` socket bridge** and **`BM-LLM-01` constrained decoding** into `ndh-mimeograph-engine`.

---

## 5. Mandatory Edge-Audit SOP (`Termux` / ARM64)

All repository work on storage-constrained ARM64 hardware follows the ephemeral four-step cycle (`Clone -> Seal -> Push -> Purge`) with a `>= 250 MB` `/data` pre-flight check:

```bash
# 1. Pre-flight storage check + shallow blob-filtered ingress
FREE_KB=$(df -k /data | awk 'NR==2 {print $4}')
[ "$FREE_KB" -lt 256000 ] && echo "ABORT: Low storage (< 250 MB)" && exit 1
git clone --depth 1 --filter=blob:limit=1m git@github.com:Borealiscodes/<REPO>.git && cd <REPO>

# 2. Verify tests, sign commit, push, and purge local working tree

node --test && git add . && git commit -S -m "" && git push -u origin main && cd ~ && rm -rf ~/ && pkg clean
```
