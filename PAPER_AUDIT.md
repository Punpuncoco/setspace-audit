# Six-preprint technical audit

Private working draft — 25 December 2026. The following assessments use six PDF copies previously saved in the research collection. Several PDFs identify their author as Anonymous; their association with Setspace is the scope of this audit, not an independent verification of authorship or credentials. The first Zenodo record was verified live; links to the remaining five records are historical identifiers from the research notes and were not accessible during this review. No paper is reproduced here. Page references are to the saved editions.

| Manuscript | Finding | Scope |
|---|---|---|
| Intrinsic Geometry of Electromagnetism | Maxwell existence result does not select topology or masses; mass table leaves theorem domain | Exact countermodel and domain mismatch |
| P versus NP | Exponential wheel cost; gravitational resource assumption says nothing about class separation | Exact lower bound on author's cost model |
| Completed Zeta from Sphaleron Path | Finite divisor zero locations do not imply completed-zeta zero locations | Missing analytic transfer theorem |
| Steinitz Divisibility of 0 Forces the Quantum Vacuum | Projection construction works; arbitrary weights and divergent Gibbs trace | Exact limitation, not a refutation of the theorem |
| The Critical Line from Zero | Rephrases the von Koch RH criterion | Equivalence, not proof |
| Generalizing the Generalized Riemann Hypothesis | Radial identity works, but RH/GRH conclusion imports external nonvanishing | Conditional, not independent |

## 1. The Intrinsic Geometry of Electromagnetism Is the Poincare Homology Sphere

[Zenodo 24616012](https://zenodo.org/records/24616012), 29-page saved edition, pp. 1–2.

**Preserved result.** On the specified ultrastatic round quotient S³/I*, a left-invariant orthonormal frame supports the displayed time-dependent null Maxwell field. Its amplitude is chosen to produce the specified total energy. Under the metric and orientation conventions, the substitution is a legitimate local and global Maxwell construction.

### 1A. Topology and energy selection do not follow

Take ANY finite subgroup G acting freely by left multiplication on SU(2), including G={1}. On S³/G with arbitrary round radius R>0, the frame X_a descends because left multiplication commutes with the right quaternionic frame action. Its curl is -2X_a/R and divergence zero. Choose arbitrary energy E>0 and A²=E/(epsilon_0 V). The same rotating field with angular frequency 2c/R solves the same Maxwell equations. In particular, S³ itself is a counterexample to the inference that the existence of this field singles out S³/I* uniquely; its fundamental group is trivial, unlike I*. Maxwell's linearity also gives a continuous family by A→tA with E→t²E. The paper's energy scale is an input, not forced by these equations.

### 1B. The mass table extends beyond the proven domain

Page 1 defines E_n=E* n/(n-1) for integer n≥2. Putting x=n-1 yields E(x)=E*(1+1/x) with x a positive integer, hence E*<E≤2E*. Page 2 instead lists negative and transcendental x for entries such as the electron (approximately 0.511 MeV, far below E*=851.405 MeV). Such entries are outside the theorem's domain. Extending the formula to real x is not itself a derivation of particle masses: for every target m≠E*, the equation has the algebraic inverse x=E*/(m-E*). Unless allowed x values are selected independently before comparing to observed masses, the matching is not predictive. No physical mass-generation mechanism follows from the Maxwell solution alone.

**Required repair:** derive the topology, physical scale, allowed x values and particle quantum numbers from independent dynamical assumptions; make preregistered predictions on unseen masses.

## 2. P versus NP

Historical record [24669947](https://zenodo.org/records/24669947), 5-page saved edition, pp. 2–5.

The manuscript constructs a primorial wheel of modulus M and minimizes a proposed cost C=M+(phi(M)/M)sqrt(x). The wheel is a trial-divisor scanner; its cost model does not establish a lower bound for all algorithms. Let phi(M)≥1. Then

C ≥ M+sqrt(x)/M ≥ 2 x^(1/4).

If x has L bits, x≥2^(L-1), so C ≥ 2·2^((L-1)/4). This is an exact uniform exponential lower bound for the stated model, even when M is optimized. It is not a statement about minimum computational complexity of primality. Agrawal–Kayal–Saxena established deterministic polynomial-time primality testing in 2004: [PRIMES is in P](https://doi.org/10.4007/annals.2004.160.781). A lower bound on a particular trial-division algorithm cannot establish P≠NP; the latter concerns every deterministic polynomial-time algorithm for at least one NP language.

### 2A. Thermodynamic ceiling is conditional

The paper explicitly assumes every modeled work unit is an irreversible bit erasure and that the generated energy remains in a fixed volume. Neither is a consequence of the Landauer principle. Logical operations can be reversible; heat can leave an open region. Landauer bounds heat of erasure under specified thermodynamic conditions, not the energy cost of every arithmetic operation. See [experimental Landauer study](https://doi.org/10.1038/nature10872) and [reversibility review](https://doi.org/10.1088/2053-1591/acebba). Even if the assumed finite physical budget holds, it constrains only that implementation: it cannot resolve an asymptotic mathematical class separation. No reduction from an NP-complete decision problem and no model-independent lower bound is supplied by the argument.

**Verdict:** the title P ≠ NP is not established by this scanner or its collapse estimate. This does not assert P=NP.

## 3. The Completed Zeta Function from the Sphaleron Path

Historical record [23161689](https://zenodo.org/records/23161689), 7-page saved edition, p. 1.

For n=p^A, the centered finite divisor polynomial Phi_n(z)=p^(-Az/2)(1+w+...+w^A), w=p^z, has zeros on Re z=0. This follows directly from roots of unity. Products over finitely many prime powers preserve that property. The paper then indicates a transition to the completed zeta Xi(z)=xi(1/2+z) and asserts that Xi(z)=0 forces |n^z|=1.

**Missing bridge:** finite divisor geometry alone does not imply this assertion. To show why a generic weighted sum does not inherit the zero-location property, define Phi_4(z)=2^(-z)+1+2^z, Phi_1(z)=1 and F(z)=Phi_4(z)+4Phi_1(z). Both summands have no zeros off the imaginary axis, but F(z)=0 implies w²+5w+1=0, w=2^z. The roots w=(-5±sqrt(21))/2 are negative real with moduli unequal to one. Each gives a complex z with nonzero real part, because Re z=log|w|/log 2. This exact counterexample rules out an unrestricted transfer of zero localization under positive sums, not RH itself or a specific proved locally uniform limit. A suitable convergence or zero-preserving theorem connecting these divisor functions to Xi must be supplied. Simply defining a Dirichlet series or displaying its Euler product for Re s>1 does not establish such a transfer to the critical strip.

A separate point: the indexing beta=2r+epsilon is a labeled successor chain. Integer addition/multiplication are used in the arithmetic construction; their physical dynamics on electroweak configurations are not established by indexing.

## 4. Steinitz Divisibility of 0 Forces the Quantum Vacuum

Historical record [23288600](https://zenodo.org/records/23288600), 3-page saved edition, pp. 1–2.

On Fock space, let P_{p,k} project to sectors divisible by p^k. With positive summable weights, H=sum w_{p,k}(I-P_{p,k}) is bounded and positive, with the vacuum as its unique zero-energy state. The absence of a positive gap follows by choosing particle numbers divisible by any finite subset of the tests. This is a valid operator construction. The paper explicitly leaves local field-theory and experimental realization outside its proof.

### Exact thermodynamic limitation

Write W=sum w_{p,k}<infinity. Since 0≤H≤WI, every eigenvalue satisfies E_n≤W. For any finite inverse temperature beta>0,

Tr(exp(-beta H)) ≥ sum_{n=0}^infinity exp(-beta W) = infinity,

already on one-mode Fock space. Thus this Hamiltonian has no trace-normalizable canonical Gibbs state at finite beta on the untruncated full Fock space. This is consistent with its strong zero-temperature limit, but distinguishes that limit from an ordinary thermal vacuum model. Further, multiplying all weights by any c>0 preserves the vacuum and rescales the nonzero energies arbitrarily. Divisibility does not select a physical Hamiltonian or its energy scale.

**Verdict:** retain the theorem. Do not equate an arithmetic characterization of an already assumed Fock vacuum with derivation of the physical quantum vacuum.

## 5. The Critical Line from Zero

Historical record [23104482](https://zenodo.org/records/23104482), one-page saved edition.

Every positive integer divides zero, so D_N=lcm(1,...,N). Prime factorization gives log D_N = sum_{p^a≤N} log p = psi(N), the Chebyshev function. This exactly recasts the classical von Koch criterion RH iff psi(N)-N=O(sqrt(N)log²N). The other equivalence, |2^z|=1 iff Re z=0, follows by exponential magnitude. Neither branch proves the error bound or shows that Xi's zeros obey the condition. [Background on prime-number error terms](https://moore.pims.math.ca/sites/default/files/lecture-extra-files/CPNTS2024_0.pdf). The title and theorem state equivalences; it would be incorrect to describe the equivalence itself as an invalid RH proof.

## 6. Generalizing the Generalized Riemann Hypothesis

Historical record [24958365](https://zenodo.org/records/24958365), 3-page saved edition, pp. 1–2.

The reflection is tau_a(z)=2a-conjugate(z). The radial-amnesia equivalences follow directly from |x^z|=x^(Re z) and reflection closure. A two-element set {a+b,a-b} with b real and nonzero illustrates why unconditional mirror closure is insufficient: paired magnitudes multiply to x^(2a), but individual points are off the vertical line. The paper itself distinguishes mirror closure from the stronger self-norm condition, so this example is not a counterexample to its stated equivalence theorem.

The specialization to zeta in Theorem 2 assumes the announced Dirichlet L-function nonvanishing theorem by Levent Alpöge ([announcement](https://alpo.ge/remark.pdf), November 2026). That hypothesis plus reflection supplies the critical-line conclusion; the radial algebra adds an equivalent restatement. This audit has not independently reviewed the external proof or its formalization. The correct classification is conditional on that external result, not an independent proof by Setspace and not a demonstrated error in Alpöge's work.

## Overall conclusion

There are valid scoped mathematical constructions in these manuscripts. The main deficiencies concern inferred physical uniqueness, extrapolation beyond theorem domains, algorithm-specific versus universal complexity bounds, and unproved analytic transfer. Each objection above states exactly which inference fails. None establishes that every statement in the collection is false. See the separate [DNA and gauge audit](README.md) for the infographic and codon claims.
