# Strong additivity of minimum output von Neumann entropy for all qubit-input channels

**Guocheng Zhen** and **Xin Wang**

[Paper and supplemental material (PDF)](paper/Strong-Additivity.pdf) · [LaTeX source](paper/Strong-Additivity.tex)

## Main result

When one channel takes a single qubit as input, can entangling its input with that of a second channel lower the minimum joint output entropy?

The paper shows that a product input always attains the minimum. For every qubit-input channel $\Phi$ and every finite-dimensional partner channel $\Psi$,

$$
S_{\min}(\Phi \otimes \Psi) = S_{\min}(\Phi) + S_{\min}(\Psi).
$$

Here $S_{\min}$ denotes the minimum output von Neumann entropy. The output dimension of $\Phi$ is arbitrary. The same identity holds for channels of any input dimension that map every pure input to a state of rank at most two.

## Reading guide

| Location | Result |
| --- | --- |
| Theorem 1, pp. 2–3 | Entanglement of formation is strongly superadditive if one bipartite marginal has rank at most two or if every vector in its support has Schmidt rank at most two. |
| Corollary 2, pp. 3–4 | In any counterexample to minimum output entropy additivity, both channels must have input, output, and environment dimensions of at least three. Any violating pure input must have Schmidt rank at least three. |
| Corollaries 3–4, pp. 4–5 | For states satisfying either condition in Theorem 1, entanglement cost equals entanglement of formation. Both are additive with any partner state. |
| Corollary 5, pp. 5–6 | For both channel classes above, classical capacity equals the single-use Holevo capacity. Both capacities are strongly additive. |

Section 5 outlines the proof of Theorem 1. The supplement begins on PDF page 12 (printed page S1). Figure S1 shows how the two cases in Sections S1 and S2 use the scalar reduction proved in Sections S3–S6.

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
