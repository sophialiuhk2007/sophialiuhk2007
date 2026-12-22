# Hi, I'm Sophia Liu 👋

I study **Computer Science, Mathematics and Statistics at Harvard** (class of 2029). I love problems where
clean mathematics becomes code that runs. My main interests are **ML theory**, **probabilistic modeling** and
**quantitative methods**.

Recently I worked on these questions.

- How can we compress a large language model to 3 bits without calibration data?
- How can gradient descent go through a stochastic simulation and learn its parameters?
- What do diffusion models compute, and does coarse-to-fine generation help for text?

I do research in the **Klein Lab** at Harvard Medical School and in the **Sompolinsky Lab** at Harvard. I also
write post-quantum cryptography for **Quip Network**.

## What I work on

**Reader-Weighted Rounding** *(CS 2420 team project, private)*
Our team wanted better 3-bit LLM weights without calibration data. We keep the quantization grid. For each
weight, we choose to round down or round up. This choice makes the logit error through the unembedding as
small as possible. On Qwen2.5-7B, WikiText-2 perplexity decreases from **11.99 to 8.78**. The baseline is
round-to-nearest on the same grid. The method needs approximately one minute of compute.

**[Learning cell-adhesion energies with autodiff](https://github.com/sophialiuhk2007/autodiff-adhesion-patterning)** *(Klein Lab, HMS)*
Cells sort themselves into patterns. The adhesion energy between cell types controls the pattern. I write
differentiable cell simulations in JAX. Then I use gradient descent through the full simulation. This finds
the adhesion energies that make a target pattern. This repository is a public preview of my Summer 2026 work.

**What do diffusion models compute?** *(CS 2243 team project, private)*
We replicated Bayesian information-restricted diffusion (BIRD) on MNIST and CelebA64. BIRD and a trained
DiT or UNet start from the same noise images, and we measure the correlation between their samples. On MNIST
with a DiT, our median correlation is 0.861, and the paper reports 0.899. All our results are within
approximately 0.04 of the paper. Next, we tested renormalization-group (coarse-to-fine) generation for text.
A coarse-to-fine unmasking order decreases the NLL of a masked diffusion language model by
**0.12 nats per token** at 16 steps. But at 128 steps, the samples become worse.

**[Did Harvard's A-grade cap change enrollment?](https://github.com/sophialiuhk2007/hodp-grade-cap-enrollment)** *(Harvard Open Data Project)*
Many students had theories about the new A-grade cap. I tested these theories on a matched-course panel from
2022–2026 registrar data. The data does not support most of the theories. With real class sizes, the
"20% + 4" rule permits approximately **37% A grades**.

Much of my research code is in private lab and course repositories. Thus my contribution graph shows only
part of my work. If this work is interesting to you, please contact me. I am always glad to talk about it!

## Post-quantum cryptography at Quip Network

I also love cryptography. At Quip Network, I implement and optimize **SHRINCS** hash-based signatures
(WOTS-C and FORS-C) for on-chain verification. I wrote Solidity verifiers and decreased their gas cost. I also
wrote a Rust signer and verifier that make the test vectors, and WASM bindings for them. This work is on
release branches, so it does not show on my contribution graph. These links show my commits.

[hashsigs-solidity](https://github.com/QuipNetwork/hashsigs-solidity/commits/shrincs-forsc/?author=sophialiuhk2007) ·
[hashsigs-rs](https://github.com/QuipNetwork/hashsigs-rs/commits/shrincs-main/?author=sophialiuhk2007)

## Things I built

| Project | |
|---|---|
| [Lecture Notebook](https://github.com/sophialiuhk2007/lecture-notebook) | A browser notebook for math and statistics lectures. It has live math input, theorem boxes, handwriting, annotated PDFs, flashcards and LaTeX export. [Try it](https://sophialiuhk2007.github.io/lecture-notebook/) |
| [VeriTrust Issuer Portal](https://github.com/sophialiuhk2007/credo-project-v2) | A verifiable-credentials issuer and verifier on Credo. It uses SD-JWT over OpenID4VCI and OpenID4VP, with selective disclosure and Apple Wallet passes. |
| [VeriTrust Wallet](https://github.com/sophialiuhk2007/AwesomeProject) | The React Native holder app for VeriTrust. It is on the App Store. |
| [MBTA station closures map](https://github.com/sophialiuhk2007/HODP) | An interactive map of MBTA service failures, made for HODP. [See it](https://sophialiuhk2007.github.io/HODP/) |
| [Academic VC](https://github.com/sophialiuhk2007/academic-vc) | My first verifiable-credentials project (2023), for diplomas and club memberships. |

I usually work with Python, JAX, PyTorch, NumPy, pandas, Rust, Solidity, TypeScript and React Native.
