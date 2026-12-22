# Sophia Liu

Harvard College '29, studying Computer Science, Mathematics and Statistics. I work on ML theory,
quantitative methods and probabilistic modeling: compressing large models without data, learning
parameters of stochastic simulations by differentiating through them, and generative models with
coarse-to-fine structure.

## Featured work

- **Reader-Weighted Rounding** (CS 2420 team project). Calibration-free 3-bit rounding for LLM weights:
  keep the quantization grid, pick floor or ceiling per weight to minimize the logit error seen by the
  unembedding. Qwen2.5-7B WikiText-2 perplexity **11.99 → 8.78** vs round-to-nearest on the same grid,
  with no calibration data. *(private; code on request)*
- **[Learning cell-adhesion energies with JAX autodiff](https://github.com/sophialiuhk2007/autodiff-adhesion-patterning)**
  (Klein Lab, Harvard Medical School). Gradient descent through a cell-sorting simulation to learn the
  adhesion-energy matrix that produces a target multicellular pattern. Public preview of Summer 2026 work.
- **RG flow matching for long disordered proteins.** Coarse-to-fine (DCT-level) flow matching with an
  analytic polymer power-law prior, trained on protein regions of ≤150 residues and tested for length
  extrapolation under a pre-registered protocol. At 400–800 residues it beats EigenFold and plain flow
  matching on radius-of-gyration error (13.8% vs 35.0% and 57.9%), but not a simple analytic size law.
  *(private)*
- **What do diffusion models compute?** (CS 2243 team project). We replicated Bayesian information-restricted
  diffusion on MNIST and CelebA64 (median sample correlation with trained DiT/UNet within ~0.04 of the paper),
  and found that coarse-to-fine unmasking lowers a masked diffusion LM's NLL by 0.12 nats/token at 16 steps
  but degrades sample quality. *(private)*
- **[Did Harvard's A-grade cap change enrollment?](https://github.com/sophialiuhk2007/hodp-grade-cap-enrollment)**
  (Harvard Open Data Project). Matched-course panel on 2022–2026 registrar data with pre-trend benchmarks;
  most student theories are not supported, and "20% + 4" permits roughly 37% A's on the real class-size
  distribution.

Research affiliations: Klein Lab (HMS) and Sompolinsky Lab (Harvard). Much of my research code lives in
private lab or course repositories; I'm happy to share more on request.

## Post-quantum cryptography: Quip Network

I implement and optimize **SHRINCS** hash-based signatures (WOTS-C, FORS-C) for on-chain verification:
Solidity verifiers with gas optimization, a Rust signer/verifier that generates the test vectors, and WASM
bindings. The work is on release branches, so it does not show on my contribution graph:
[hashsigs-solidity commits](https://github.com/QuipNetwork/hashsigs-solidity/commits/shrincs-forsc/?author=sophialiuhk2007) ·
[hashsigs-rs commits](https://github.com/QuipNetwork/hashsigs-rs/commits/shrincs-main/?author=sophialiuhk2007).

## Software

| Project | |
|---|---|
| [Lecture Notebook](https://github.com/sophialiuhk2007/lecture-notebook) | Browser notebook for math and statistics lectures: live math input, theorem boxes, handwriting, annotated PDFs, flashcards, LaTeX export. [Open it](https://sophialiuhk2007.github.io/lecture-notebook/) |
| [VeriTrust Issuer Portal](https://github.com/sophialiuhk2007/credo-project-v2) | Verifiable-credentials issuer and verifier on Credo: SD-JWT over OpenID4VCI/VP, selective disclosure, Apple Wallet passes |
| [VeriTrust Wallet](https://github.com/sophialiuhk2007/AwesomeProject) | React Native holder app for VeriTrust, on the App Store |
| [MBTA station closures map](https://github.com/sophialiuhk2007/HODP) | HODP interactive map of MBTA service failures. [View it](https://sophialiuhk2007.github.io/HODP/) |

**Tools:** Python · JAX · PyTorch · NumPy/pandas · Rust · Solidity · TypeScript · React Native
