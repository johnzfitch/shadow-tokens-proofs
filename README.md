# Shadow Tokens: Mathematical Proofs

*The spectral symbol of the Eichler kernel*

John Zachary Fitch (zack@internetuniverse.org) · ORCID [0009-0007-7953-1531](https://orcid.org/0009-0007-7953-1531)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25745551.svg)](https://doi.org/10.5281/zenodo.25745551)

**DOI:** [10.5281/zenodo.25745551](https://doi.org/10.5281/zenodo.25745551) (all versions; resolves to the latest). Release `v1.0.0` is archived as [10.5281/zenodo.25745553](https://doi.org/10.5281/zenodo.25745553).

The paper is [`02p-shadow-tokens-proofs.pdf`](02p-shadow-tokens-proofs.pdf), 17 pages. This repository also has the LaTeX source.

## Abstract

Shadow tokens are a short record of the past sessions with a language model. The shadow token pipeline puts the sessions on a line by recency, projects this history onto the modes of a kernel, and reconstructs the past from the projections with a filter. We prove the six theorems behind the pipeline.

Theorems 1 to 5 are about its steps. A sum over the pieces of a step function gives the projection onto each mode exactly. For sessions spread like the Petersson measure, the Petersson weights are the canonical ones. The filter keeps mode 0 best, then mode 1, and so on, and combining sessions does not change this order. If only the first modes are kept, the smoothness of the shadow controls the error. This truncation leaves the recency-invariant mode as it is, and a spectral gap bounds the error outside that mode.

Theorem 6 is about the operator the pipeline uses, T<sub>PT</sub>, convolution by the Eichler kernel in log coordinates. On the whole line it is the unique operator that commutes with translations and has the symbol |Γ(k/2+iξ)|<sup>2</sup>/Γ(k). Up to the factor 2<sup>−k</sup> this is the dilation spectral density of the lowest-weight vector of weight k, and it is strictly decreasing. On the whole line we also have T<sub>PT</sub> = h(L<sub>k</sub>), where L<sub>k</sub> is the recency operator and Euler’s beta integral gives h. On a bounded history T<sub>PT</sub> is the compression of that operator, and it does not commute with L<sub>k</sub>. There the strict ordering of its eigenvalues comes from the strict total positivity of the kernel.

## Files

| Path | What it is |
|---|---|
| `02p-shadow-tokens-proofs.pdf` | the paper |
| `02p-shadow-tokens-proofs.tex` | its LaTeX source |
| `shadow_series.bib` | the bibliography |

## Lean proofs

Results of this paper are proved in Lean 4 with Mathlib, in [`lean/EichlerKernel`](https://github.com/johnzfitch/lean-proofs/tree/main/lean/EichlerKernel) and [`lean/ShadowTokens`](https://github.com/johnzfitch/lean-proofs/tree/main/lean/ShadowTokens) of the repository [`lean-proofs`](https://github.com/johnzfitch/lean-proofs). The `README.md` there says which statements are proved, where the formal statement differs from the paper, and what is not formalized.

## The source

The LaTeX source uses Etch & Sketch, my own LaTeX style, which is not public. So the PDF in this repository is the reference copy, and the source is here to be read.

## Use of AI

The paper says in its text what language models did in this work.

## License

The paper and its figures are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE).
