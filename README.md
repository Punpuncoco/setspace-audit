# Setspace: independent technical audit

**Draft for review · 25 December 2026**

An examination of the DNA and electroweak claims associated with Ryan Hendrix's publicly presented Setspace material (as supplied in screenshots). This is a critique of mathematical statements, not a judgment of the author's qualifications. Corrections and independently reproducible evidence are welcome.

## Executive verdict

| Claim or interpretation | Assessment |
|---|---|
| N/P coordinates recover the known 1BNA duplex | Consistent with ordinary chemistry; not an independent Setspace prediction |
| Duplex nitrogen count contains information beyond GC count | Refuted: exact affine identity |
| Nitrogen uniquely separates every duplex codon equivalence class across genetic codes | Refuted under the stated map; standard-code-only result is not refuted |
| Absolute atomic number is twice electroweak Chern–Simons number | Obstructed under large gauge invariance; a gauge-fixed index is a different claim |

## 1. DNA: an exact chemical identity

Canonical bases contain A = 5, T = 2, G = 5, C = 3 nitrogen atoms. Consequently AT contains 7 and GC contains 8. For a canonical duplex of length L, with g GC pairs,

**N = 7L + g.**

For fixed L, nitrogen count is bijective with GC count. It contributes zero conditional information beyond GC count: I(Y; N | g,L) = 0 for any target Y. No electroweak model is needed to derive this identity.

### The 1BNA example

The supplied infographic reports 92 nitrogen atoms, 22 phosphorus atoms, 12 base pairs and a recovered sequence. The published [1BNA structure](https://www.rcsb.org/structure/1BNA) is the synthetic dodecamer CGCGAATTCGCG determined by X-ray crystallography in 1981. Its 8 GC and 4 AT pairs give 8×8 + 4×7 = 92 nitrogen atoms. Two unphosphorylated 12-base strands have 2×11 = 22 internucleotide phosphate groups.

The global nitrogen count leaves choose(12,8) × 2^12 = **2,027,520 possible oriented sequences** with identical base composition by GC count. This is an exact ambiguity, not an empirical estimate. It does not disprove decoding that additionally uses spatial coordinates, grouped residues and canonical pairing.

Indeed, the ordered nitrogen counts of a paired residue distinguish A–T (5,2), T–A (2,5), G–C (5,3), and C–G (3,5). The infographic explicitly uses element identity, anonymous residue groups, coordinates and canonical pairing. Those are the decoding inputs. Recovering an already measured structure is not equivalent to predicting a previously unknown sequence or deriving molecular geometry from the electroweak vacuum.

The selected elements H=1, N=7 and P=15 are odd, while C=6 and O=8 are even. Therefore on this five-element inventory, the proposed Mersenne filter and a simple odd-atomic-number filter select exactly the same elements. This observation does not establish physical causation.

## 2. Codon counterexample — scope matters

Let rc(c) denote the reverse complement and F(c) = (AA(c), AA(rc(c))). For a canonical three-base duplex N(c)=21+GC(c). The standard code may be made injective by adding nitrogen count; that scoped claim is not contradicted here.

But in [NCBI translation table 5](https://www.ncbi.nlm.nih.gov/Taxonomy/taxonomyhome.html/index.cgi?chapter=tgencodes), TCT and AGA are reverse complements, both encode serine, and both contain one GC base on the chosen strand. Hence F(TCT)=F(AGA)=(S,S) and N(TCT)=N(AGA)=22 despite their distinct sequences. A universal extension of this particular decoder is false. Any reverse-complement-invariant duplex descriptor fails on this pair.

This conclusion assumes the ordered amino-acid-pair definition of F; if a different map is intended, the author should specify it explicitly. The example does not refute a claim restricted to the standard code.

## 3. Gauge-theoretic obstruction

With conventional normalization and suitable boundary conditions, a large SU(2) gauge transformation of winding k changes the Chern–Simons functional by an integer: N_CS(A^U)=N_CS(A)+k (up to a sign convention). Thus Z=2N_CS would shift by 2k on gauge-equivalent configurations. Absolute atomic number, the nuclear proton count, cannot change under such a change of electroweak gauge representative.

**Conditional conclusion:** the proposed equality cannot define a gauge-invariant absolute atomic number on the full quotient by large gauge transformations. Modulo 2, the vacuum/sphaleron labels can be meaningful; they do not identify individual elements. If Z is only a gauge-fixed arithmetic index, there is no contradiction, but an additional physical construction is required to identify it with atomic number.

For further context, see the [CERN review on electroweak sphalerons and vacuum winding](https://cds.cern.ch/record/2940303/files/2508.09989.pdf), section 5. The objection is conditional on the physical identification, not a claim that all of Setspace is false.

## 4. Reproducible arithmetic checks

Run the following with Python 3 (standard library only):

```python
from math import comb
from itertools import product
N = dict(A=5,T=2,G=5,C=3)
comp = dict(A='T',T='A',G='C',C='G')
rc = lambda c: ''.join(comp[b] for b in reversed(c))
count = lambda c: sum(N[b]+N[comp[b]] for b in c)
for c in map(''.join,product('ATGC',repeat=3)):
    assert count(c) == 21+sum(b in 'GC' for b in c)
assert rc('TCT') == 'AGA'
assert count('TCT') == count('AGA') == 22
assert count('CGCGAATTCGCG') == 92
assert comb(12,8)*2**12 == 2027520
print('All arithmetic checks passed.')
```

The translation labels must separately be checked against NCBI Table 5. This snippet does not verify the full electroweak theory, crystallographic coordinates or an unpublished implementation.

## What would constitute new evidence?

- A precise definition of the Setspace map and its physical observables, with gauge-invariant derivation.
- A blinded prediction on new data, with no access to residue identities or target sequence, against an ordinary chemical baseline supplied with the same inputs.
- A measurable prediction that differs from established chemistry, with uncertainty and a falsification criterion.

## References

1. Drew et al. (1981), [Structure of a B-DNA dodecamer: conformation and dynamics, PDB 1BNA](https://doi.org/10.2210/pdb1BNA/pdb).
2. [NCBI: The Genetic Codes](https://www.ncbi.nlm.nih.gov/Taxonomy/taxonomyhome.html/index.cgi?chapter=tgencodes), Tables 1 and 5.
3. [CERN electroweak review](https://cds.cern.ch/record/2940303/files/2508.09989.pdf), section 5.

**Limitations:** The public claims here are taken from the supplied screenshots. The full Setspace derivation and original source code have not been independently reproduced in this draft. No claim is made about peer-review status or credentials. No Lean proof has been built as part of this repository yet.
