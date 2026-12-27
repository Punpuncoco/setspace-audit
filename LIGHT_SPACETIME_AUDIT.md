# Can light uniquely determine spacetime? An exact counterexample audit

27 December 2026 · Independent technical analysis

## 1. Claim and scope

The supplied screenshot of Ryan Hendrix (@WhatMathMeans), dated 27 December 2026, asserts that light traces the shape of spacetime one-to-one, rendering its topology readable, and that light, gravity and mathematical logic belong to the same quantum field. The author expressly distinguishes this from saying light's geometry is matter. We respect that distinction.

We test precise consequences of a one-to-one reconstruction claim, not the author's character or qualifications. The results below are standard differential-geometric obstructions with explicit counterexamples. They are not a purported disproof of every conceivable theory of quantum gravity.

| Interpretation | Result |
|---|---|
| Unparametrized light rays determine the spacetime metric up to isometry | **False**: Theorem 1 |
| Complete source-free Maxwell two-form solutions determine that metric | **False**: Theorem 2 |
| Local optical observations determine global topology | **False**: Theorem 3 |
| Classical electromagnetic data alone determine gravitational curvature, even in coupled vacuum Einstein–Maxwell | **False**: Theorem 4 |
| Sufficient global causal data can recover conformal structure | True under appropriate causal hypotheses; not contradicted here |
| Light, gravity and mathematical logic are one quantum field | Not a defined mathematical proposition in the supplied post; no action, observables or reconstruction theorem supplied |

## 2. Theorem 1 — Non-injectivity of null-geodesic reconstruction

Let (M,g) be a smooth time-oriented Lorentzian four-manifold with signature (-,+,+,+). Let Ω be any smooth positive function and define g̃ = Ω²g. Write f = log Ω.

**Claim.** The two metrics have precisely the same oriented unparametrized null geodesics. They need not be isometric, and their curvature can differ.

**Proof.** Since g̃(k,k)=Ω²g(k,k), their null cones agree. Substituting g̃ into the Levi-Civita connection formula gives

$$\widetilde\Gamma^\mu_{\nu\rho}-\Gamma^\mu_{\nu\rho}=\delta^\mu_\nu\partial_\rho f+\delta^\mu_\rho\partial_\nu f-g_{\nu\rho}g^{\mu\sigma}\partial_\sigma f.$$

Indeed, differentiate g̃_{νρ}=Ω²g_{νρ}, use g̃^{μν}=Ω⁻²g^{μν}, and cancel the common factor Ω² in the three metric derivatives. Let k be tangent to an affinely parametrized g-null geodesic. Contracting the connection difference twice with k gives

$$\widetilde\nabla_k k=\nabla_k k+2k(f)k-g(k,k)\mathrm{grad}_g f=2k(f)k.$$

The acceleration is parallel to k, so the curve is a g̃-geodesic after reparametrization. Explicitly set k̃=Ω⁻²k. Then

$$\widetilde\nabla_{\tilde k}\tilde k=\Omega^{-4}(\widetilde\nabla_k k-2k(f)k)=0.$$

Applying the same argument with Ω⁻¹ proves the converse. ∎

### Explicit curvature witness

Choose H>0 and M=(-∞,0)×R³, with coordinates (η,x,y,z). Compare

$$g=-d\eta^2+dx^2+dy^2+dz^2,\qquad \tilde g=\frac{1}{H^2\eta^2}g.$$

The first metric is flat. The second is a flat-slicing patch of de Sitter space. Both are defined on exactly the same manifold, with the same point identification and time orientation. Their null rays coincide.

For completeness, compute the curvature directly. With f=-log(-Hη), f'=-1/η, f''=1/η². The four-dimensional Ricci transformation from a flat background is

$$\tilde R_{\mu\nu}=-2\partial_\mu\partial_\nu f-g_{\mu\nu}\Box f+2\partial_\mu f\partial_\nu f-2g_{\mu\nu}(\partial f)^2.$$

Here □f=−1/η² and (∂f)²=−1/η². Substitution gives R̃₀₀=−3/η², R̃ᵢⱼ=3δᵢⱼ/η², R̃₀ᵢ=0. Thus

$$\tilde R_{\mu\nu}=3H^2\tilde g_{\mu\nu},\qquad \tilde R=12H^2\ne 0=R[g].$$

Scalar curvature is an isometry invariant. These metrics are not isometric. Assume an inverse map from the full set of unparametrized light rays to the metric up to isometry exists. Applying it to their identical ray data must return the same isometry class, contradicting the distinct scalar curvatures. **No such inverse exists on this class of spacetimes.**

This is not an approximation, a finite sample, or a failure of a numerical reconstruction algorithm. It is exact non-injectivity. Null curves can determine at most conformal geometry by themselves. Clock readings, calibrated affine parameters or other metric-scale-sensitive measurements are additional data.

## 3. Theorem 2 — Even the entire source-free Maxwell solution space is conformally invariant

On an oriented four-dimensional Lorentzian manifold, a source-free electromagnetic field strength is a differential two-form F satisfying

$$dF=0,\qquad d(\star_gF)=0.$$

For any p-forms α,β, the Hodge star is defined by α∧*β = ⟨α,β⟩_g vol_g. Under g̃=Ω²g, the inner product on p-forms scales by Ω⁻²ᵖ, and the volume form scales by Ωⁿ. Consequently

$$\star_{\tilde g}|_{\Lambda^p}=\Omega^{n-2p}\star_g|_{\Lambda^p}.$$

In n=4, p=2, the exponent is zero. The differential operator d is metric-independent. Therefore both Maxwell equations are identical for g and g̃, and their solution spaces as sets of two-forms on M are equal, not merely isomorphic. ∎

In the metric pair in Section 2, take any k>0 and the nonzero propagating field

$$F=\cos(k(\eta-z))(d\eta-dz)\wedge dx.$$

Its exterior derivative is zero because the derivative of the cosine is proportional to dη−dz, whose wedge with itself vanishes. In flat coordinates the only nonzero independent components are F₀₁=cos(k(η−z)) and F₃₁=−cos(k(η−z)). For ν=1, the divergence is −∂η cos(k(η−z))−∂z cos(k(η−z))=0; all other components vanish by x-independence. Equivalently, the density √|det g| g^{μα}g^{νβ} F_{αβ} is invariant under conformal rescaling in four dimensions, so the same field solves Maxwell on both metrics.

The same nonzero field, and indeed every source-free solution two-form, is compatible with two non-isometric background metrics. This does not assert that all observer-dependent measurements are identical: observer normalization, proper time, energy density, source dynamics, matter coupling and gravitational backreaction may break the degeneracy. This theorem concerns test-field Maxwell theory on a prescribed background, not identical nonzero fields in two self-consistent Einstein–Maxwell solutions.

## 4. Theorem 3 — Local light data cannot uniquely recover global topology

Consider M₁=R×R³ and M₂=R×T³, where T³=R³/(LZ)³ for L>0. Equip both with the flat product Lorentzian metric, descending from −dt²+dx²+dy²+dz². The quotient map from M₁ to M₂ is a local isometry: on each sufficiently small neighborhood, it is a diffeomorphism preserving the metric. But

$$\pi_1(M_1)=0,\qquad \pi_1(M_2)=\mathbb Z^3.$$

The computation follows because R and R³ are contractible and the fundamental group of a product of three circles is Z³. Hence the manifolds are not even homeomorphic.

For integer m≠0 set k=2πm/L. The two-form F=cos(k(t−z))(dt−dz)∧dx is invariant under all lattice translations, so it descends to M₂; its pullback is the corresponding field on M₁. The one-forms dx and dz here are globally defined translation-invariant forms on the torus, not derivatives of globally defined real coordinate functions. Both fields solve source-free Maxwell by Section 3. Any sufficiently small observation patch has exactly the same metric, field, and local light propagation in the two models. Thus local optical data cannot uniquely distinguish their global topologies. ∎

The limitation is essential: global data can distinguish the examples, e.g. light returning around a compact spatial direction or multiple images. Under appropriate distinguishing/causality hypotheses, the complete causal relation of a spacetime determines its topology and conformal structure (Malament's theorem). This is compatible with our counterexample, which concerns local observations. Even complete causal relations do not remove the conformal metric ambiguity of Theorem 1.

## 5. Theorem 4 — Gravitational curvature is not determined by the electromagnetic field

To address the objection that fixed-background Maxwell ignores dynamics, take the coupled classical source-free Einstein–Maxwell system, with zero cosmological constant:

$$G_{\mu\nu}=8\pi G T^{EM}_{\mu\nu},\qquad dF=d(\star F)=0.$$

Set F=0, so T^{EM}=0. On R⁴ compare the flat metric in null coordinates with the Brinkmann plane-wave metric

$$ds^2=-2du\;dv+dx^2+dy^2+Q(x,y)du^2,\qquad Q=A(x^2-y^2),\quad A\ne0.$$

The flat case is Q=0. The inverse metric has g^{uv}=−1, g^{vv}=−Q, g^{uu}=0 and transverse identity. The only potentially nonzero Christoffels (up to lower-index symmetry) are Γⁱᵤᵤ=−∂ᵢQ/2 and Γᵛᵤᵢ=−∂ᵢQ/2 for i=x,y. In the Riemann sign convention R^ρ_{σμν}=∂μΓ^ρ_{νσ}−∂νΓ^ρ_{μσ}+Γ^ρ_{μλ}Γ^λ_{νσ}−Γ^ρ_{νλ}Γ^λ_{μσ}, substitution gives R_{uiuj}=−∂ᵢ∂ⱼQ/2, up to Riemann symmetries, and the only potentially nonzero Ricci component is Rᵤᵤ=−(Qₓₓ+Qᵧᵧ)/2. For the proposed Q,

$$R_{uu}=0,\quad R_{uxux}=-A,\quad R_{uyuy}=A.$$

The full Ricci tensor vanishes, but the Riemann tensor does not. Both metrics solve vacuum Einstein–Maxwell with exactly the same zero electromagnetic two-form; they are not isometric because one has vanishing Riemann tensor and the other does not. ∎

Thus knowing the electromagnetic configuration alone does not fix the gravitational configuration, even in the coupled classical equations. The witness uses F=0 and is distinct from the nonzero test-field witness in Section 3. It is not a claim that a future unified theory is logically impossible. Such a theory must, however, explain these independent classical solution sectors and recover experimentally tested field equations.

## 6. What must a proposed unification establish?

The statement that mathematical logic is part of the same quantum field has no specified mathematical meaning in the screenshot. Logic is ordinarily the framework for propositions and inference; a quantum field theory requires defined degrees of freedom, observables and dynamics. A proposed identification needs at least:

1. A defined domain and codomain for the reconstruction map, including what optical data it consumes and which equivalence relation is allowed (isometry, conformal equivalence, or something else).
2. A proof of injectivity or a new physical observable that resolves the explicit conformal degeneracy.
3. A distinction between local and complete global data, and assumptions under which topology reconstruction is possible.
4. A classical or quantum action, symmetry and gauge transformation laws, field content, quantization or operator algebra, and an explicit definition of what 'logic' means as a physical degree of freedom.
5. Recovery of the Maxwell and gravitational sectors, including vacuum gravitational waves, and an independently testable prediction beyond established theories.

A picture, however suggestive, is not a reconstruction theorem. If 'one-to-one' only means conformal geometry, the first two counterexamples no longer refute that narrowed claim; it then coincides with an established fact and requires additional evidence of novelty. If it means full metric from null rays or source-free electromagnetic forms, it is contradicted exactly.

## 7. Reproducible symbolic calculation

Run with Python 3 and SymPy (pip install sympy). The assertions compare exact symbolic expressions; no floating-point thresholds are used. They independently check the explicit metric examples, while the general proofs above establish the relevant statements by deduction.

~~~python
import sympy as s
from itertools import product

def curvature(g, X):
    n = len(X)
    inv = g.inv()
    S = s.simplify
    G = [[[S(sum(inv[a,d]*(s.diff(g[d,c],X[b])
        +s.diff(g[d,b],X[c])-s.diff(g[b,c],X[d]))
        for d in range(n))/2) for c in range(n)]
        for b in range(n)] for a in range(n)]
    def R(a,b,c,d):
        return S(s.diff(G[a][d][b],X[c])
            -s.diff(G[a][c][b],X[d])
            +sum(G[a][c][e]*G[e][d][b]
            -G[a][d][e]*G[e][c][b] for e in range(n)))
    Ric = s.Matrix(n,n,lambda b,d:S(sum(R(a,b,a,d)
                                          for a in range(n))))
    scalar = S(s.trace(inv*Ric))
    def lowered(a,b,c,d):
        return S(sum(g[a,e]*R(e,b,c,d) for e in range(n)))
    return Ric, scalar, lowered

def maxwell(g,X,F):
    n=len(X)
    # det g is negative for each Lorentzian example
    density=s.simplify(s.sqrt(-g.det())*g.inv()*F*g.inv())
    dF=[s.simplify(s.diff(F[b,c],X[a])+s.diff(F[c,a],X[b])
             +s.diff(F[a,b],X[c])) for a,b,c in product(range(n),repeat=3)]
    div=[s.simplify(sum(s.diff(density[a,b],X[a])
                          for a in range(n))) for b in range(n)]
    assert all(v==0 for v in dF+div)

eta=s.symbols('eta',negative=True)
x,y,z=s.symbols('x y z',real=True)
H,k=s.symbols('H k',positive=True)
X=(eta,x,y,z)
g=s.diag(-1,1,1,1)
gt=g/(H**2*eta**2)
R0,r0,_=curvature(g,X)
R1,r1,_=curvature(gt,X)
assert R0==s.zeros(4) and r0==0
assert (R1-3*H**2*gt).applyfunc(s.simplify)==s.zeros(4)
assert s.simplify(r1-12*H**2)==0
c=s.cos(k*(eta-z))
F=s.zeros(4)
F[0,1]=c; F[1,0]=-c
F[3,1]=-c; F[1,3]=c
maxwell(g,X,F); maxwell(gt,X,F)

u,v,A=s.symbols('u v A',real=True)
Q=A*(x*x-y*y)
pp=s.Matrix([[Q,-1,0,0],[-1,0,0,0],
             [0,0,1,0],[0,0,0,1]])
R2,r2,low=curvature(pp,(u,v,x,y))
assert R2==s.zeros(4) and r2==0
assert s.simplify(low(0,2,0,2)+A)==0
assert s.simplify(low(0,3,0,3)-A)==0
print('PASS: flat/de Sitter Ricci, Maxwell, and vacuum pp-wave checks')
~~~

## References and scope notes

- E. Gourgoulhon, [Geometry and Physics of Black Holes](https://people-lux.obspm.fr/gourgoulhon/bh16/bholes.pdf), Lorentzian geometry and null geodesics.
- [General relativity lecture notes, UC Davis](https://lim.physics.ucdavis.edu/teaching/files/gr-notes-partiii.pdf), conformal transformations.
- N. P. Landsman, [Foundations of General Relativity](https://www.math.ru.nl/~landsman/FGRBook2022-online.pdf), Section 5.11, causal structure and Malament-type reconstruction.
- [Cosmic topology (Scholarpedia)](https://var.scholarpedia.org/article/Cosmic_Topology), local geometry versus global topology.
- [Gravitational wave lecture notes, Nikhef](https://www.nikhef.nl/~t32/gwaves.pdf), gravitational radiation.

This is a mathematical audit of the supplied public statement, not a full review of all Setspace manuscripts. The analytic proofs and exact symbolic examples are not Lean formalizations. No claim of novelty for conformal invariance is made. Corrections, precise alternate definitions and reproducible counterarguments are welcome.
