# Principal Dirichlet L-Gas — Papers

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20350825.svg)](https://doi.org/10.5281/zenodo.20350825)

This repository archives two companion papers on the **principal Dirichlet L-gas**:
the additive/multiplicative entropy decomposition of the Bost–Connes-type
statistical-mechanical measure $p_n = n^{-\sigma}/L(\sigma, \chi_0; q)$ on
positive integers coprime to a modulus $q$.

The two papers are independent: each can be read without the other.

---

## Contents

### 1. `main_paper.pdf` — Sister paper (mathematical)

**Title**: Shannon Entropy of the Principal Dirichlet L-Gas: Chain Rule and
Modulus-Refinement Invariance

**Abstract** (excerpt): For each integer $q \geq 1$ and real $\sigma > 1$, the
measure $p_n = n^{-\sigma}/L(\sigma, \chi_0; q)$ on positive integers coprime to
$q$ admits two orthogonal entropy decompositions — an additive one via the
residue label $A(n) = n \bmod q$, and a multiplicative one via prime
factorization. The two decompositions yield a single closed-form identity that
refines the classical Riemann-gas entropy formula by a chain rule on the
residue label. The underlying invariance generalizes to all cumulants of
$\log n$. At the Bost–Connes critical point $\sigma \to 1^+$, the between-class
variance stays finite and equals $(q/\varphi(q))^2 \sum_{\chi \neq \chi_0}
|L(1, \chi)|^2$; for prime $q \equiv 3 \pmod 4$ the real-quadratic component
reads off the class number $h(-q)$ as a directly measurable spike. The
between-class variance $\kappa_2^{\mathrm{between}}(\sigma; q)$ is closed
within the Dirichlet L-family modulo $q$ alone (self-reference closure), and
admits a $\sigma$-Taylor expansion at $\sigma = 1^+$ whose coefficients
$C_m(q)$ lift to convolutions of $L(s, \chi)$ at $s = 1$. The class-number
spike at the real-quadratic character is confined to the leading term
$R(q) = C_0(q)$; the orthogonal $q \to \infty$ asymptotic of $R(q)$ is given
by Katsurada–Matsumoto (1994). The Shannon identity is verified numerically
at 50-digit precision for $q \in \{1, 3, 4, 5, 6\}$, $\sigma \in \{2, 3, 5\}$,
and the prime-power chain $q \in \{3, 9, 27\}$, where the invariant total
agrees to $10^{-50}$.

21 pages.

### 2. `companion_wave_rg.pdf` — Physics-side companion (non-mathematical)

**Title**: The Wave-RG Reading of the L-Gas — Reading the Principal Dirichlet
L-Gas as Physics

A companion note that reads the same system through three established physics
frameworks: **statistical mechanics**, **wave optics**, and **Wilsonian RG**.
The companion catalogues the literal formula isomorphisms between the L-gas
and the boson partition function / envelope-phase decomposition /
discrete-step exact-RG flow, with an explicit statement of scope:

> The isomorphism is a (formula) ↔ (formula) relation, not a (physics) ↔
> (physics) relation. The equation match implies structural agreement, but no
> physical reality, no experimental detectability, and no universality-class
> membership are claimed.

The companion ends by pinpointing the arithmetic-only structures (class-number
spike, conductor decomposition, self-reference closure) that fall outside the
reach of the wave-RG framework and live only on the number-theoretic side of
the sister paper.

14 pages.

---

## Relation between the two papers

The two papers are two sides of the same system:

- The **main paper** proves the closed-form arithmetic structure of the L-gas.
- The **companion** organizes the physical skeleton in which those closed
  forms live, and marks where the skeleton ends.

They share the central object — the principal Dirichlet L-gas — and meet at
the Bost–Connes critical point $\sigma \to 1^+$, where the arithmetic content
of the finite residue (class numbers, conductor decomposition, self-reference
closure) surfaces.

Neither paper needs the other for reading.

---

## Citation

See `CITATION.cff` for machine-readable citation metadata, or use the Zenodo
DOI assigned to the release.

Canonical DOIs (Zenodo):

- **Concept DOI** (always resolves to the latest version):
  [`10.5281/zenodo.20350824`](https://doi.org/10.5281/zenodo.20350824)
- **Version DOI** for v1.0:
  [`10.5281/zenodo.20350825`](https://doi.org/10.5281/zenodo.20350825)

If you cite only the main paper:

> Ogawa, R. (2026). *Shannon Entropy of the Principal Dirichlet L-Gas: Chain
> Rule and Modulus-Refinement Invariance.* In *Principal Dirichlet L-Gas —
> Papers* (v1.0). Zenodo. https://doi.org/10.5281/zenodo.20350825

If you cite only the companion:

> Ogawa, R. (2026). *The Wave-RG Reading of the L-Gas — Reading the Principal
> Dirichlet L-Gas as Physics.* In *Principal Dirichlet L-Gas — Papers* (v1.0).
> Zenodo. https://doi.org/10.5281/zenodo.20350825

---

## License

The PDFs are released under the **Creative Commons Attribution 4.0
International License (CC BY 4.0)**. See `LICENSE` for the notice and a link
to the full legal code.

---

## Author

Ryohei Ogawa &lt;arutisu44@gmail.com&gt;
