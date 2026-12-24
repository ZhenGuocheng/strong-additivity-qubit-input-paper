# Strong additivity of minimum output von Neumann entropy for all qubit-input channels

**Guocheng Zhen** and **Xin Wang**

[arXiv:2612.35180](https://arxiv.org/abs/2612.35180) · [PDF with supplement](./paper/Strong-Additivity.pdf) · [LaTeX source](./paper/Strong-Additivity.tex) · [Lean 4 proofs](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean) · [Citation](#citation)

This repository contains the paper and its supplemental material. The [companion Lean 4 repository](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean) contains the formal statements, proofs and verification instructions.

## Main result

When one channel takes a single qubit as input, can entangling its input with that of a second channel lower the minimum joint output entropy?

The paper shows that a product input always attains the minimum. For every qubit-input channel $\Phi$ and every finite-dimensional partner channel $\Psi$,

$$
S_{\min}(\Phi \otimes \Psi) = S_{\min}(\Phi) + S_{\min}(\Psi).
$$

Here $S_{\min}$ denotes the minimum output von Neumann entropy. The output dimension of $\Phi$ is arbitrary. The same identity holds for channels of any input dimension that map every pure input to a state of rank at most two.

## Reading guide

The entropy identity above is Corollary 2. Its proof applies Theorem 1 to the state obtained by dilating both channels. The same theorem gives the results on entanglement and classical communication in Corollaries 3–5.

| Paper | Result | Lean 4 |
| --- | --- | --- |
| [Theorem 1](./paper/Strong-Additivity.tex#L209), pp. 2–3 | Entanglement of formation is strongly superadditive if one bipartite marginal has rank at most two or if every vector in its support has Schmidt rank at most two. | [Inequality](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L61) |
| [Corollary 2](./paper/Strong-Additivity.tex#L273), pp. 3–4 | Minimum output entropy is strongly additive for both channel classes above. A violation requires input, output and environment dimensions of at least three on both sides, and Schmidt rank at least three for any violating pure input. | [Additivity](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L81) · [Witness](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L175) · [Dimensions](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/WitnessResults.lean#L42) |
| [Corollary 3](./paper/Strong-Additivity.tex#L340), p. 4 | For a state satisfying either condition of Theorem 1, entanglement of formation is additive with any partner state. | [Product states](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L87) |
| [Corollary 4](./paper/Strong-Additivity.tex#L372), p. 5 | Under the same conditions, entanglement cost equals entanglement of formation and is additive with any partner. A lower bound also holds for correlated extensions. | [Cost and additivity](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L94) · [Extensions](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L101) |
| [Corollary 5](./paper/Strong-Additivity.tex#L449), pp. 5–6 | A bound on Holevo information at fixed average input yields strong additivity of the single-use Holevo capacity and classical capacity for both channel classes. The two capacities coincide for each such channel. | [Fixed average](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L141) · [All averages](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L190) · [Capacities](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/88c726096912910ffcbacdb325314ab01bd00f96/StrongAdditivity/PaperStatements.lean#L156) |

## From the supplement to Lean

Section 5 outlines the proof of Theorem 1. The supplement begins on PDF page 12 (printed page S1). Figure S1 shows how the two cases in Sections S1 and S2 use the scalar reduction proved in Sections S3–S6.

The [Lean proof guide](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/main/StrongAdditivity/README.md) follows these six sections. To look up an individual equation or lemma, use the [paper index](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean/blob/main/StrongAdditivity/PaperIndex.md). To build the proofs and run the checks locally, see [Verification](https://github.com/ZhenGuocheng/strong-additivity-qubit-input-lean#verification).

## Build the PDF

The LaTeX source includes the bibliography, the TikZ figure, and the supplement. With a TeX distribution that includes pdfLaTeX, run the following from the repository root.

```sh
cd paper
mkdir -p build
for pass in 1 2 3; do
  pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build Strong-Additivity.tex || exit 1
done
```

The three passes resolve cross-references and bookmarks. The rebuilt PDF is written to `paper/build/Strong-Additivity.pdf`, leaving the supplied PDF unchanged.

## Citation

[arXiv:2612.35180v1](https://arxiv.org/abs/2612.35180v1) · Quantum Physics (quant-ph) · Submitted 21 December 2026

```bibtex
@misc{zhen2026strongadditivity,
  author        = {Zhen, Guocheng and Wang, Xin},
  title         = {Strong additivity of minimum output {von Neumann} entropy for all qubit-input channels},
  year          = {2026},
  eprint        = {2612.35180},
  archivePrefix = {arXiv},
  primaryClass  = {quant-ph},
  url           = {https://arxiv.org/abs/2612.35180}
}
```
