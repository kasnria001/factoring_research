# Factoring Research

This repository presents an English account of a classical semiprime factorization project. It includes a formal algorithm specification, an input-dependent complexity analysis, and separate finite work models for the public RSA-1024 challenge.

| Document | Contents |
| --- | --- |
| [Formal algorithm and complexity](docs/algorithm.pdf) · [LaTeX source](docs/algorithm.tex) | Numbered pseudocode for the combined algorithm, arithmetic primitives, search scheduling, finite-length domain checks, and complexity by input family. |
| [RSA-1024 cost report](docs/rsa1024-cost.md) | Fixed-input checks, observed arithmetic costs, certified branch-specific bounds, and the conditional work budget for the tuned portfolio. |
| [Improved GNFS cost report](docs/rsa1024-gnfs.md) | Historical GNFS hardware calibrations and a distinct model for the proposed two-prime lattice variant. The report gives the assumptions behind each quantity and preserves the original units. |
| [Research paper](paper/main.pdf) · [LaTeX source](paper/main.tex) | An arXiv-style manuscript with proofs of the principal constructions, a map of the earlier work, and a summary of the RSA-1024 estimates. |

The input size <i>n</i> is the binary length of <i>N</i> = <i>p</i><i>q</i>. The project obtains deterministic polynomial-time or 2<sup>⌈<i>n</i><sup>1/4</sup>⌉</sup> poly(<i>n</i>) bounds on specified input families. For the stated combined classical machine, the tight worst-case expected bit time is exp(Θ(√(<i>n</i> log <i>n</i>))). The RSA-1024 challenge remains unresolved by this project.

The [public challenge integer](data/RSA-1024.txt) is included verbatim. The research notes and benchmark provenance are pinned to [the source archive](https://github.com/kasnria001/factoring_algorithm/tree/f02ee4bdf38a5441392595c07efb929d8a2fc786).

Research and manuscripts by [kasnria001](https://github.com/kasnria001).

## Rebuild the PDFs

With latexmk and a standard TeX Live installation, run these commands from the repository root.

~~~sh
mkdir -p build/paper build/algorithm
latexmk -pdf -halt-on-error -interaction=nonstopmode -outdir=build/paper paper/main.tex
latexmk -pdf -halt-on-error -interaction=nonstopmode -outdir=build/algorithm docs/algorithm.tex
~~~

The paper is an arXiv-style preprint. The source uses the standard LaTeX article class and an embedded bibliography.
