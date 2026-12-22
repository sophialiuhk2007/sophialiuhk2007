# Hi, I'm Sophia 👋

I study **Computer Science, Mathematics and Statistics at Harvard**. I'm interested in **machine learning**,
**computational biology** and **cryptography**.

## Research

- **Klein Lab** and **Sompolinsky Lab**, Harvard
- **Learning cell-adhesion energies with autodiff (Summer 2026).** I use JAX to differentiate through cell-sorting
  simulations and learn the adhesion energy matrix that produces a target multicellular pattern.
  [`autodiff-adhesion-patterning`](https://github.com/sophialiuhk2007/autodiff-adhesion-patterning) is a limited
  public preview of this work.
- **Revision sweeps for Next-Concept Models.** I let a coarse-to-fine Next-Concept Model see its finer levels and,
  at sampling time, re-noise and redraw each level in sweeps, which cuts TinyStories generative perplexity from
  16.03 to 11.70 (27% lower) at an equal number of network calls. *(private)*
- **Reader-Weighted Rounding (CS 2420 team project).** A calibration-free rounding rule for 3-bit LLM weights that
  keeps an existing quantization grid and only chooses floor or ceiling for each weight. On Qwen2.5-7B, it cuts
  WikiText-2 perplexity from 11.99 to 8.78 compared with round-to-nearest. *(private)*

Most of my research code is in private lab repositories or tied to manuscripts in preparation. I'm happy to share
more on request.

## Post-quantum cryptography: Quip Network

I also love cryptography. I implemented **SHRINCS** hash-based signatures (WOTS-C, FORS-C) for on-chain
verification and decreased the gas cost of the Solidity verifiers. I also work on lowering signing and
key-generation costs on hardware, by testing hardware implementations of these signatures.

This work was accepted for two work-in-progress talks at the
[Post-Quantum Cryptography for Blockchains Workshop](https://ssresearch26.umbc.edu/call-for-papers/pqc-workshop/)
(PQC4B, co-located with SSR 2026): *Evaluating Hybrid Hash-Based Hardware Wallets: Performance and Security*
(first author) and *State Safety in Hash-Based Hardware Wallets: Persistence, Rollback, and Recovery*.

[My hashsigs-solidity commits](https://github.com/QuipNetwork/hashsigs-solidity/commits/shrincs-forsc/?author=sophialiuhk2007) ·
[My hashsigs-rs commits](https://github.com/QuipNetwork/hashsigs-rs/commits/shrincs-main/?author=sophialiuhk2007)

## Selected projects

| Project | Description |
|---|---|
| [**Lecture Notebook**](https://github.com/sophialiuhk2007/lecture-notebook) | A notebook for math and statistics lectures that runs in the browser: live math as you type, theorem and definition boxes, handwriting, PDF readings with comments, study mode and flashcards, export to PDF or LaTeX. [Open it →](https://sophialiuhk2007.github.io/lecture-notebook/) |
| [**VeriTrust Issuer Portal**](https://github.com/sophialiuhk2007/credo-project-v2) | Verifiable-credentials platform built on Credo: template-driven SD-JWT issuance (OpenID4VCI), selective disclosure, OpenID4VP verification and Apple Wallet passes |
| [**VeriTrust Wallet**](https://github.com/sophialiuhk2007/veritrust-wallet) | React Native holder app for VeriTrust, on the App Store |
| [**Harvard A-grade cap & enrollment**](https://github.com/sophialiuhk2007/harvard-a-grade-cap-enrollment) | Tested whether Harvard's new A-grade cap (20% of a class plus 4 students) changed which courses students take, using 12 terms of registrar enrollment data. Found no shift beyond normal year-to-year variation, and estimated that the cap still allows about 36% A's. |
| [**MBTA station closures map**](https://github.com/sophialiuhk2007/mbta-station-closures-map) | HODP interactive map of where MBTA service failures occur |
| **HackHarvard judge scheduling** *(private)* | Judge scheduler for the HackHarvard hackathon, built on an OR-Tools CP-SAT model that assigns judges to projects across rounds. It respects track eligibility, balances judge workloads and then maximizes judges' track preferences. |

For fun, I made [Manifold Studio](https://sophialiuhk2007.github.io/manifold-studio/), an app to design, generate
and solve paper-folding puzzles, with 3D playback.

**Languages and tools:** Python · JAX · NumPy/pandas · Rust · Solidity · TypeScript · React Native · Node.js
