# MATH_INDEX.md — Where Every Math Primitive Lives
1. **Aitchison Simplex Logit Calibration (`clr`)**
- **Formula:** `clr(z)_i = z_i - mean(z)` (projects logits onto zero-sum hyperplane `H`)
- **Proved in:** `AppendixC_Verification.lean` (`clr_sum_zero`, `clr_shift_invariant`)
- **Metric Bounds:** `AppendixD_Metric.lean` (`cauchy_schwarz`, `aitchison_triangle_sq`)
2. **PBJ Orthogonal Steering (`SO(k)` vs. Offline Ablation)**
- **Rule:** Skip ablation on `< 0.5B` models (`Tinkering/Reality.md`); use `dwm` / `ara` only at
`1.5B–3B+` (`8b-is/llm-belie-fs`)
- **Non-Interference Condition:** `U_ablate^T * Omega = 0` (steering plane must be
orthogonal to ablated refusal subspace)
3. **Exact Zero-Float Runtime Arithmetic (`p/q * 2^m` & `Q16.16`)**
- **Scale Encoding:** `alpha = (p / q) * 2^m` with `Q_BASE = 60060`, `gcd(p, q) = 1` (`8b-is/
omnispherepop` `crates/ospop-core/src/pqm.rs`)
- **Rounding:** Two-limb base-`2^24` Euclidean division with round-to-nearest ties-to-even
(`pqm_scale_rne_i64`)
- **Audio Waveguides:** `Q16.16` fixed-point resonance (`<= 680–780 Hz` low-pass ceiling)
4. **32k Cloud Context Hygiene**
- **Reset Ceiling:** `T_reset <= 13,000` tokens; bookend invariants at Position 0 (`Z_sink`)
and query at end (`Z_rec`)
