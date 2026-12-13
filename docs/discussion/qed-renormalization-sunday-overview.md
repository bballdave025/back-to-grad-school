# A Sunday-morning overview of QED, loop diagrams, and renormalization

🌱 Happy Sunday! I suspect that's a sprout rather than a liturgically misplaced palm frond. We are safely in Advent.

And what a wonderful little Sunday-morning curiosity: how to extract finite predictions from apparently infinite mathematical quantities, recover the magnetic moment of the electron, and understand why the fundamental constants of nature aren't necessarily constant with respect to energy scale.

I looked back at our previous discussions. I recovered three closely related subjects:

- **August 3, 2026:** Dimensional regularization, $4-\epsilon$ dimensions, Wilson's renormalization group, and ’t Hooft and Veltman's work.
- **August 10, 2026:** The QED beta function, the running electromagnetic coupling, and its connection to electroweak theory.
- **December 7, 2026:** The fine-structure constant, its scale dependence, and our discussion of numerical physics.

I couldn't definitively recover the specific Schwinger equation you remember, but I strongly suspect it was his extraordinary 1948 result:

**Schwinger's one-loop correction**

$$\boxed{\frac{g_e-2}{2}=\frac{\alpha}{2\pi}+\mathcal O(\alpha^2)}$$

$$\frac{\alpha}{2\pi}\approx 0.00116141$$

Dirac's theory predicts $g=2$ at tree level. Schwinger's calculation gives the first quantum radiative correction to that prediction.

It involves precisely the kind of one-loop Feynman diagram you want to calculate. Interestingly, although that diagram contains a divergent contribution, the part responsible for Schwinger's magnetic-moment correction is itself finite.

We'll get to that, as well as the beta function and dimensional regularization. They belong to the same mathematical story.

*Export note: This Markdown edition reconstructs the original overview, retaining its sections, equations, and mathematical results. Interactive plots and SVG diagrams are represented by portable sketches, descriptions, and equations rather than live widgets. A few minor notational clarifications are included. The user subsequently confirmed that the Schwinger equation above was the one remembered.*

# 1. Our textbooks and starting point

I think you've combined the names of two excellent physics textbook authors:

- David J. Griffiths — *Introduction to Elementary Particles*, with his spinless ABC toy theory in Chapter 6, *The Feynman Calculus*.
- John David Jackson — *Classical Electrodynamics*.
- Francis Halzen and Alan Martin — *Quarks and Leptons*.

In fact, Chapter 7 of Halzen and Martin has the wonderfully appropriate title **Loops, Renormalization, Running Coupling Constants, and All That.**

I'll start with Griffiths' ABC theory, transition to actual spinor QED, and take us somewhat beyond the introductory particle physics treatment into QFT proper.

Throughout, we'll use natural units,

$$\hbar=c=1,$$

and the metric convention

$$g^{\mu\nu}=\operatorname{diag}(1,-1,-1,-1).$$

# 2. Zero loops: Griffiths' ABC theory

Suppose the universe contains three scalar fields, $A,B,C$, with an interaction Lagrangian

$$\mathcal L_{\rm int}=-gABC.$$

Our Feynman rules are particularly simple.

| Element | Mathematical contribution |
|---|---|
| Interaction vertex | $-ig$ |
| Internal scalar propagator | $\displaystyle\frac{i}{q^2-m^2+i0}$ |
| Momentum conservation at vertex | $(2\pi)^4\delta^{(4)}(\sum p)$ |
| Independent loop momentum | $\displaystyle\int\frac{d^4k}{(2\pi)^4}$ |

## 2.1. The simplest possible decay

Consider

$$A\longrightarrow B+C.$$

```text
 B, p₂       C, p₃
     \       /
      \     /
       ●  −ig
       |
       |
      A, p₁
```

One vertex, zero internal lines, zero loops.

Momentum conservation gives

$$p_1^\mu=p_2^\mu+p_3^\mu.$$

Using the convention in which the diagram gives $i\mathcal M$,

$$i\mathcal M=-ig,$$

so

$$|\mathcal M|^2=g^2.$$

The decay width in the rest frame of $A$ is

$$\Gamma=\frac{|\mathbf p|}{8\pi m_A^2}|\mathcal M|^2,$$

where

$$|\mathbf p|=\frac{\sqrt{[m_A^2-(m_B+m_C)^2][m_A^2-(m_B-m_C)^2]}}{2m_A}.$$

And, as you remember,

$$\tau=\frac{\hbar}{\Gamma}.$$

We've gone from a Lagrangian to an experimentally measurable lifetime. No infinities, no problems.

## 2.2. Tree-level scattering

Consider one contribution to

$$A+B\longrightarrow A+B$$

through exchange of a virtual $C$ particle.

```text
 B, p₄              A, p₃
     \              /
      ●------------●
     /     C, q     \
 A, p₁              B, p₂
```

Two vertices, one internal propagator, zero loops.

For this contribution,

$$i\mathcal M=(-ig)\frac{i}{q^2-m_C^2+i0}(-ig).$$

Therefore,

$$\boxed{\mathcal M=-\frac{g^2}{q^2-m_C^2+i0}}$$

The important observation is that the internal momentum is completely determined by external momenta:

$$q^\mu=p_1^\mu-p_4^\mu.$$

There is no free momentum over which we need to integrate.

The other allowed tree-level channel can be evaluated in exactly the same manner and added coherently to the amplitude.

**This is the crucial distinction between tree-level and loop-level diagrams.**

---

# 3. One loop: where infinity first appears

Let's allow the $A$ particle to interact with the $B$ and $C$ fields before propagating onward.

```text
            B, k
         /--------\
 p -----●          ●----- p
         \--------/
            C, p−k
```

$$p^\mu=k^\mu+(p-k)^\mu$$

The total momentum is fixed, but the individual internal momenta are not.

We know the external four-momentum $p^\mu$, but any $k^\mu$ consistent with the propagators contributes to the amplitude.

The amputated diagram gives

$$(-ig)^2\int\frac{d^4k}{(2\pi)^4}\frac{i}{k^2-m_B^2+i0}\frac{i}{(p-k)^2-m_C^2+i0}.$$

And here it is. **Our first divergent loop integral.**

## 3.1. Power counting

At very large momentum,

$$k^2\gg m_B^2,m_C^2,|p^2|,$$

the essential behavior of the integral, following Wick rotation to Euclidean momentum, is

$$I\sim\int^\infty\frac{d^4k_E}{k_E^4}.$$

The four-dimensional radial volume element is

$$d^4k_E=2\pi^2 k_E^3\,dk_E.$$

Consequently,

$$I\sim 2\pi^2\int^\infty\frac{dk_E}{k_E}.$$

But

$$\int_K^\Lambda\frac{dk}{k}=\ln\frac{\Lambda}{K}.$$

Therefore,

$$\boxed{\lim_{\Lambda\to\infty}\ln\frac{\Lambda}{K}=\infty.}$$

That's a logarithmic ultraviolet divergence.

**Watch the ultraviolet divergence develop.** Normalized integral from $K$ to $\Lambda$:

| Cutoff ratio $\Lambda/K$ | Integral $\ln(\Lambda/K)$ |
|---:|---:|
| $10^1$ | 2.30259 |
| $10^2$ | 4.60517 |
| $10^4$ | 9.21034 |
| $10^6$ | 13.81551 |
| $10^8$ | 18.42068 |

Every additional decade of allowed momentum contributes another $\ln(10)$, irrespective of how high the momentum already is.

The divergence isn't principally due to a particle's mass going to zero or a propagator encountering a particular finite momentum. It arises because the theory permits contributions from arbitrarily high virtual momenta.

---

# 4. Regularization: working in $4-\epsilon$ dimensions

Here we encounter the mathematics you've been wanting to revisit.

Rather than impose an abrupt momentum cutoff $\Lambda$, let's analytically continue the dimension of the momentum integral:

$$\boxed{d=4-\epsilon.}$$

Then our asymptotic integral behaves like

$$\begin{aligned}
I_d&\sim\int_K^\infty dk\,k^{d-5}\\
&=\int_K^\infty dk\,k^{-1-\epsilon}\\
&=\frac{K^{-\epsilon}}{\epsilon},
\end{aligned}$$

for $\epsilon>0$.

Introduce an arbitrary mass scale $\mu$ to preserve the appropriate dimensions:

$$\begin{aligned}
\mu^\epsilon I_d&=\frac1\epsilon\left(\frac{\mu}{K}\right)^\epsilon\\
&=\frac1\epsilon\exp\left(\epsilon\ln\frac{\mu}{K}\right).
\end{aligned}$$

Taylor expand:

$$\boxed{\mu^\epsilon I_d=\frac1\epsilon+\ln\frac{\mu}{K}+\mathcal O(\epsilon).}$$

Look at what just happened.

Our ugly logarithmic infinity has been separated into a singular term $1/\epsilon$ and a finite logarithm carrying information about energy scales.

That's the elementary mathematical mechanism behind a tremendous amount of modern particle physics.

## 4.1. The actual loop calculation

Let's return to the scalar loop, suppressing its overall coupling and Minkowski factors temporarily.

We use the Feynman parameter identity

$$\frac1{AB}=\int_0^1dx\,\frac1{[xA+(1-x)B]^2}.$$

Combining the propagator denominators and shifting the integration variable, we obtain a Euclidean integral of the form

$$B(p^2)=\mu^\epsilon\int_0^1dx\int\frac{d^d\ell_E}{(2\pi)^d}\frac1{(\ell_E^2+\Delta)^2},$$

where

$$\Delta=xm_B^2+(1-x)m_C^2-x(1-x)p^2-i0.$$

Now introduce one of the great workhorse identities of perturbative QFT:

$$\int\frac{d^d\ell_E}{(2\pi)^d}\frac1{(\ell_E^2+\Delta)^n}=\frac1{(4\pi)^{d/2}}\frac{\Gamma(n-d/2)}{\Gamma(n)}\Delta^{d/2-n}.$$

For $n=2$ and $d=4-\epsilon$,

$$B(p^2)=\frac{\mu^\epsilon}{(4\pi)^{2-\epsilon/2}}\Gamma\left(\frac\epsilon2\right)\int_0^1dx\,\Delta^{-\epsilon/2}.$$

The Gamma function has a pole at zero:

$$\Gamma\left(\frac\epsilon2\right)=\frac2\epsilon-\gamma_E+\mathcal O(\epsilon).$$

*Original plot: $\Gamma(z)$ near $z=0^+$ rises without bound, approximately as $1/z-\gamma_E$. Dimensional regularization exposes the divergence as a pole.*

Expanding all the remaining factors yields

$$\boxed{\begin{aligned}
B(p^2)=\frac1{16\pi^2}\int_0^1dx\bigg[&\frac2\epsilon-\gamma_E+\ln4\pi\\
&-\ln\frac{\Delta}{\mu^2}\bigg]+\mathcal O(\epsilon).
\end{aligned}}$$

There is our first properly evaluated divergent one-loop integral.

Notice that the divergent term is independent of the external momentum $p^\mu$. That fact will let us remove it using a local mass counterterm.

Many textbooks instead use $d=4-2\epsilon$. In that notation, the same pole is written $1/\epsilon$, rather than $2/\epsilon$. Nothing physical changes.

---

# 5. Renormalization: why this isn't merely subtracting infinity from infinity

Regularization and renormalization are distinct operations.

Regularization gives us a mathematically controlled representation of a divergent quantity. Renormalization tells us how to define the physical parameters of our theory.

For the scalar field, introduce a bare mass $m_0$ and renormalized mass $m_R$:

$$m_0^2=m_R^2+\delta m^2.$$

Write the self-energy as $\Sigma(p^2)$, using the propagator convention

$$D(p)=\frac{i}{p^2-m_R^2-\delta m^2-\Sigma(p^2)}.$$

The physical mass should occur at the pole of the propagator. For a stable particle, impose

$$D^{-1}(p)\big|_{p^2=m_R^2}=0.$$

Therefore,

$$\delta m^2=-\Sigma(m_R^2).$$

The renormalized self-energy becomes

$$\boxed{\Sigma_R(p^2)=\Sigma(p^2)-\Sigma(m_R^2).}$$

For the logarithmically divergent loop we just calculated, both terms contain the same ultraviolet pole.

Schematically,

$$\begin{aligned}
\Sigma_R(p^2)={}&C\left[\frac2\epsilon+f(p^2)\right]\\
&-C\left[\frac2\epsilon+f(m_R^2)\right]\\
={}&C[f(p^2)-f(m_R^2)].
\end{aligned}$$

The pole disappears before we take the regulator away.

$$\lim_{\epsilon\to0}\Sigma_R(p^2)=\text{finite}.$$

For a stable particle, one can additionally impose a unit-residue condition by field renormalization. If $A$ is unstable, as in Griffiths' original decay example, the full propagator instead has a complex pole; I've used the stable-particle case here to demonstrate the subtraction cleanly.

The fundamental point is that we never independently measure the bare mass. We measure the physical mass, which already includes interactions.

Having used that measured mass to fix a parameter, we can then predict other quantities.

**We have not discarded the entire loop correction. We have retained its physically predictive momentum dependence.**

---

# 6. Actual QED: back to tensors and spinors

The QED Lagrangian is

$$\boxed{\mathcal L_{\rm QED}=-\frac14F_{\mu\nu}F^{\mu\nu}+\bar\psi(i\gamma^\mu\partial_\mu-m)\psi-e\bar\psi\gamma^\mu\psi A_\mu.}$$

Here,

$$F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu,$$

and

$$\{\gamma^\mu,\gamma^\nu\}=2g^{\mu\nu}\mathbf 1.$$

Our scalar toy-model propagators have become matrix-valued and tensor-valued objects.

| Diagram element | Rule |
|---|---|
| Fermion propagator (directed solid line) | $\displaystyle\frac{i(\not p+m)}{p^2-m^2+i0}$ |
| Photon propagator (wavy line; Feynman gauge) | $\displaystyle\frac{-ig_{\mu\nu}}{q^2+i0}$ |
| Interaction vertex (two fermion legs, one photon leg) | $-ie\gamma^\mu$ |

As usual,

$$\not p=\gamma^\mu p_\mu.$$

## 6.1. Tree-level electron-muon scattering

Let's choose electron-muon scattering instead of electron-electron scattering so we don't initially need to account for identical-particle exchange.

$$e^-+\mu^-\longrightarrow e^-+\mu^-.$$

```text
 e−, p₃              μ−, p₄
      \              /
       ●~~~~~~~~~~~~●
      /      γ, q    \
 e−, p₁              μ−, p₂
```

Single virtual photon exchange, with momentum transfer $q=p_1-p_3$.

Reading the Feynman diagram directly gives

$$\begin{aligned}
i\mathcal M={}&[\bar u(p_3)(-ie\gamma^\mu)u(p_1)]\\
&\times\frac{-ig_{\mu\nu}}{q^2+i0}\\
&\times[\bar u(p_4)(-ie\gamma^\nu)u(p_2)].
\end{aligned}$$

Simplify:

$$\boxed{\mathcal M=\frac{e^2}{q^2}[\bar u(p_3)\gamma^\mu u(p_1)][\bar u(p_4)\gamma_\mu u(p_2)].}$$

Here and below, the external $u$ spinors have the masses appropriate to their respective particles.

This is just a current-current interaction,

$$\mathcal M=\frac{e^2}{q^2}J_e^\mu(J_{\rm muon})_\mu,$$

with the Lorentz indices contracted through the photon propagator.

## 6.2. From amplitude to measurable cross section

For unpolarized scattering, we average over the initial spins and sum over final spins:

$$\overline{|\mathcal M|^2}=\frac14\sum_{\rm spins}|\mathcal M|^2.$$

Use the completeness relation

$$\sum_s u^{(s)}(p)\bar u^{(s)}(p)=\not p+m.$$

Then

$$\begin{aligned}
\overline{|\mathcal M|^2}={}&\frac{e^4}{4q^4}\\
&\times\operatorname{Tr}[(\not p_3+m_e)\gamma^\mu(\not p_1+m_e)\gamma^\nu]\\
&\times\operatorname{Tr}[(\not p_4+m_\mu)\gamma_\mu(\not p_2+m_\mu)\gamma_\nu].
\end{aligned}$$

And there are our old friends, the gamma-matrix trace identities:

$$\operatorname{Tr}(\gamma^\mu\gamma^\nu)=4g^{\mu\nu},$$

$$\begin{aligned}
\operatorname{Tr}(\gamma^\alpha\gamma^\beta\gamma^\mu\gamma^\nu)=4(&g^{\alpha\beta}g^{\mu\nu}\\
&-g^{\alpha\mu}g^{\beta\nu}\\
&+g^{\alpha\nu}g^{\beta\mu}).
\end{aligned}$$

In the ultrarelativistic limit, neglecting the particle masses, the result reduces to

$$\boxed{\overline{|\mathcal M|^2}=2e^4\frac{s^2+u^2}{t^2}.}$$

Where $s,t,u$ are, of course, the Mandelstam variables, with $t=q^2$.

Finally,

$$\frac{d\sigma}{d\Omega}=\frac1{64\pi^2s}\overline{|\mathcal M|^2}$$

for elastic two-body scattering in the center-of-momentum frame.

That's our graduate-school review. Now the fun begins.

---

# 7. The three fundamental one-loop corrections in QED

There are three basic ultraviolet-divergent one-loop structures that we need to renormalize.

```text
Electron self-energy: Σ(p̸)
       /~~~~~~~~\
 -----●----------●-----

Vacuum polarization: Π^{μν}(q)
          /----\
 ~~~~~~~~●      ●~~~~~~~~
          \----/

Vertex correction: Λ^μ(p′,p)
          ~ photon
          ~
          ●
         / \
        ●~~~●
       /     \
```

- **Electron self-energy:** Electron mass and field renormalization.
- **Vacuum polarization:** Photon field and electric charge renormalization.
- **Vertex correction:** Interaction vertex renormalization and Schwinger's magnetic moment.

For a connected diagram with $I$ internal lines and $V$ vertices, the number of independent loop momenta is

$$L=I-V+1.$$

Every one of these diagrams has $L=1$.

Let's calculate them.

# 8. The electron self-energy

The electron emits and reabsorbs a virtual photon.

Applying our Feynman rules,

$$\begin{aligned}
-i\Sigma(p)={}&\mu^\epsilon\int\frac{d^dk}{(2\pi)^d}\\
&\times(-ie\gamma^\mu)\frac{i(\not p-\not k+m)}{(p-k)^2-m^2+i0}\\
&\times(-ie\gamma^\nu)\frac{-ig_{\mu\nu}}{k^2+i0}.
\end{aligned}$$

After collecting the factors,

$$\boxed{\Sigma(p)=-ie^2\mu^\epsilon\int\frac{d^dk}{(2\pi)^d}\frac{\gamma^\mu(\not p-\not k+m)\gamma_\mu}{[k^2+i0][(p-k)^2-m^2+i0]}.}$$

The numerator requires some gamma-matrix algebra.

In four dimensions,

$$\gamma^\mu\gamma^\alpha\gamma_\mu=-2\gamma^\alpha,$$

but in $d$ dimensions,

$$\boxed{\gamma^\mu\gamma^\alpha\gamma_\mu=(2-d)\gamma^\alpha.}$$

Also,

$$\gamma^\mu\gamma_\mu=d\mathbf1.$$

Therefore,

$$\gamma^\mu(\not p-\not k+m)\gamma_\mu=(2-d)(\not p-\not k)+dm.$$

This is a subtle and important aspect of dimensional regularization: we must consistently continue the tensor and gamma-matrix algebra as well as the momentum integration.

Terms proportional to $\epsilon$ may multiply terms proportional to $1/\epsilon$, leaving finite, nonzero contributions.

## 8.1. Combining the denominators

Introduce a Feynman parameter:

$$\frac1{AB}=\int_0^1dx\,\frac1{[xA+(1-x)B]^2}.$$

Choose

$$\ell^\mu=k^\mu-xp^\mu.$$

Then

$$\Delta=xm^2-x(1-x)p^2-i0.$$

The odd terms in $\ell$ vanish upon integration, leaving

$$\begin{aligned}
\Sigma(p)={}&-ie^2\mu^\epsilon\int_0^1dx\int\frac{d^d\ell}{(2\pi)^d}\\
&\times\frac{(2-d)(1-x)\not p+dm}{(\ell^2-\Delta+i0)^2}.
\end{aligned}$$

We've reduced the actual QED self-energy to essentially the same master integral that we evaluated for Griffiths' scalar toy model.

Define

$$C_{\rm UV}=\frac2\epsilon-\gamma_E+\ln4\pi.$$

Then

$$\begin{aligned}
\Sigma(p)=\frac{e^2}{16\pi^2}\int_0^1dx\,&[(2-d)(1-x)\not p+dm]\\
&\times\left[C_{\rm UV}-\ln\frac{\Delta}{\mu^2}\right]+\mathcal O(\epsilon).
\end{aligned}$$

Extracting just the divergent contribution gives

$$\boxed{\Sigma_{\rm UV}(p)=\frac{\alpha}{4\pi}C_{\rm UV}(-\not p+4m).}$$

Here,

$$\alpha=\frac{e^2}{4\pi}.$$

This is the one-loop ultraviolet divergence of the electron self-energy in Feynman gauge.

Notice its structure. The divergent terms are proportional to

$$\not p\qquad\text{and}\qquad m.$$

These are precisely the structures already present in the free Dirac Lagrangian:

$$\bar\psi i\not\partial\psi,\qquad m\bar\psi\psi.$$

We don't need to invent a fundamentally new interaction to absorb the divergence.

That is a central feature of a renormalizable theory.

---
# 9. Vacuum polarization: the running coupling emerges

Now we'll examine the photon propagator correction.

The photon interacts with a virtual electron-positron loop.

The mathematical expression is

$$\begin{aligned}
i\Pi^{\mu\nu}(q)={}&(-1)\mu^\epsilon\int\frac{d^dk}{(2\pi)^d}\\
&\times\operatorname{Tr}\left[(-ie\gamma^\mu)\frac{i(\not k+m)}{k^2-m^2+i0}\right.\\
&\left.\qquad\times(-ie\gamma^\nu)\frac{i(\not k+\not q+m)}{(k+q)^2-m^2+i0}\right].
\end{aligned}$$

The extra minus sign comes from the closed fermion loop.

Evaluating the trace produces

$$\begin{aligned}
N^{\mu\nu}=4\big[&k^\mu(k+q)^\nu+k^\nu(k+q)^\mu\\
&-g^{\mu\nu}k\cdot(k+q)+m^2g^{\mu\nu}\big].
\end{aligned}$$

Naive power counting suggests a quadratic divergence.

However, gauge invariance forces the vacuum-polarization tensor to be transverse:

$$\boxed{q_\mu\Pi^{\mu\nu}=0.}$$

Consequently, its tensor structure must be

$$\boxed{\Pi^{\mu\nu}(q)=(q^\mu q^\nu-q^2g^{\mu\nu})\Pi(q^2).}$$

This is already telling us something profound. The symmetry of the theory constrains what kinds of infinities can occur.

With a consistent regulator, the apparent quadratic ultraviolet divergence reduces to a logarithmic divergence in the scalar function $\Pi(q^2)$.

Combining denominators, shifting the loop momentum, and performing the tensor integration yields

$$\Pi(q^2)=\frac{2\alpha}{\pi}\int_0^1dx\,x(1-x)\left[C_{\rm UV}-\ln\frac{m^2-x(1-x)q^2-i0}{\mu^2}\right].$$

But

$$\int_0^1dx\,x(1-x)=\frac16.$$

Thus,

$$\boxed{\Pi_{\rm UV}=\frac{\alpha}{3\pi}C_{\rm UV}.}$$

Once again, the infinity has a simple structure that can be absorbed into an existing term in the Lagrangian, this time the electromagnetic field term,

$$-\frac14F_{\mu\nu}F^{\mu\nu}.$$

## 9.1. The finite result

Define the electric charge at zero momentum transfer using

$$\Pi_R(q^2)=\Pi(q^2)-\Pi(0).$$

The ultraviolet pole disappears, and we're left with

$$\boxed{\Pi_R(q^2)=-\frac{2\alpha}{\pi}\int_0^1dx\,x(1-x)\ln\left(\frac{m^2-x(1-x)q^2-i0}{m^2}\right).}$$

That's a finite, nontrivial prediction.

For spacelike momentum transfer,

$$Q^2=-q^2>0,$$

define the screening correction

$$\Delta\alpha(Q^2)=-\Pi_R(-Q^2).$$

At high energy, $Q^2\gg m^2$,

$$\boxed{\Delta\alpha(Q^2)\simeq\frac{\alpha}{3\pi}\left(\ln\frac{Q^2}{m^2}-\frac53\right).}$$

The effective electromagnetic coupling is then approximately

$$\alpha_{\rm eff}(Q^2)=\frac{\alpha(0)}{1-\Delta\alpha(Q^2)}.$$

The coupling increases as we probe shorter distances.

*Original illustration: at large distances, vacuum polarization produces more screening and a smaller effective $\alpha$; at short distances, less screening and a larger effective $\alpha$. This is a heuristic visualization. The actual quantum vacuum is not a collection of stationary classical particle pairs.*

This brings us directly to the beta function we previously discussed.

# 10. The QED beta function

For one charged Dirac fermion of unit charge, the one-loop beta functions are

$$\boxed{\beta(e)\equiv\mu\frac{de}{d\mu}=\frac{e^3}{12\pi^2}+\mathcal O(e^5).}$$

Or, equivalently,

$$\boxed{\beta(\alpha)\equiv\mu\frac{d\alpha}{d\mu}=\frac{2\alpha^2}{3\pi}+\mathcal O(\alpha^3).}$$

In a mass-independent renormalization scheme these are the one-loop RG equations; for the physical effective charge, the corresponding behavior is approached at energies well above the fermion mass.

Integrate the differential equation:

$$\frac{d\alpha}{\alpha^2}=\frac2{3\pi}\frac{d\mu}{\mu}.$$

Then

$$\frac1{\alpha(\mu)}=\frac1{\alpha(\mu_0)}-\frac2{3\pi}\ln\frac{\mu}{\mu_0}.$$

And finally,

$$\boxed{\alpha(\mu)=\frac{\alpha(\mu_0)}{1-\frac{2\alpha(\mu_0)}{3\pi}\ln(\mu/\mu_0)}.}$$

**Explore the running fine-structure constant.** The original interactive graph plotted the percentage increase in $\alpha$ as a function of $\mu/\mu_0$, with a choice of one, two, or three active fermions of unit charge. Its formula was

$$\alpha^{-1}(\mu)=137.036-N_f\frac{2}{3\pi}\ln(\mu/\mu_0).$$

This toy running-coupling model assumes equally charged fermions with no mass thresholds. It is not the full Standard Model prediction.

Observe the chain of reasoning:

$$\begin{aligned}
\text{Loop integral}&\longrightarrow\text{ultraviolet divergence}\\
&\longrightarrow\text{regularization}\\
&\longrightarrow\text{renormalization}\\
&\longrightarrow\text{finite logarithm}\\
&\longrightarrow\text{running coupling}.
\end{aligned}$$

The infinity was not simply a useless nuisance. Its structure contained information about the scale dependence of the interaction.

---

# 11. The vertex correction: Julian Schwinger's masterpiece

Now we arrive at the calculation I suspect you particularly wanted.

```text
 Tree level                One-loop correction
      ~                           ~
      ~                           ~
      ●                           ●
     / \                         / \
    /   \                       ●~~~●
   p     p′                    /     \
                              p       p′
```

Tree level: $\Gamma^\mu=\gamma^\mu$, $g=2$.

One-loop correction: $\Lambda^\mu(p',p)$, $\Delta g=\alpha/\pi$.

The full vertex is

$$-ie\Gamma^\mu=-ie[\gamma^\mu+\Lambda^\mu].$$

The one-loop correction is

$$\boxed{\begin{aligned}
\Lambda^\mu(p',p)={}&-ie^2\mu^\epsilon\int\frac{d^dk}{(2\pi)^d}\\
&\times\frac{\gamma^\alpha(\not p'-\not k+m)\gamma^\mu(\not p-\not k+m)\gamma_\alpha}{[k^2+i0][(p'-k)^2-m^2+i0][(p-k)^2-m^2+i0]}.
\end{aligned}}$$

This looks considerably less friendly than our scalar toy model, but the underlying calculational tools are the same.

## 11.1. The Dirac and Pauli form factors

For on-shell external fermions, Lorentz covariance, parity symmetry, and current conservation allow us to express the vertex matrix element in the form

$$\boxed{\Gamma^\mu=F_1(q^2)\gamma^\mu+F_2(q^2)\frac{i\sigma^{\mu\nu}q_\nu}{2m},}$$

where

$$q^\mu=p'^\mu-p^\mu,$$

and

$$\sigma^{\mu\nu}=\frac i2[\gamma^\mu,\gamma^\nu].$$

The two form factors have distinct physical meanings.

| Form factor | Meaning | Tree-level value |
|---|---|---:|
| $F_1(0)$ | Electric charge normalization | 1 |
| $F_2(0)$ | Anomalous magnetic moment | 0 |

The magnetic moment is related to these through

$$g=2[F_1(0)+F_2(0)].$$

Using the physical charge normalization,

$$F_1(0)=1,$$

we get

$$\frac{g-2}{2}=F_2(0).$$

Our problem has become: calculate $F_2(0)$.

## 11.2. The Gordon identity

You probably remember this from your Dirac-equation work:

$$\boxed{\bar u(p')\gamma^\mu u(p)=\bar u(p')\left[\frac{(p'+p)^\mu}{2m}+\frac{i\sigma^{\mu\nu}q_\nu}{2m}\right]u(p).}$$

It lets us separate the convection-current and spin-dependent contributions to the vertex.

That second term is where the magnetic moment lives.

## 11.3. Evaluating the loop

Now we need three Feynman parameters:

$$\frac1{ABC}=2\int_0^1dx\int_0^{1-x}dy\,\frac1{[xA+yB+zC]^3},$$

where

$$z=1-x-y.$$

Assign $x,y$ to the two electron propagators and $z$ to the photon propagator. Shift the loop momentum by $xp'+yp$.

Using the on-shell conditions

$$p^2=p'^2=m^2,$$

the combined denominator becomes

$$(\ell^2-\Delta+i0)^3,$$

with

$$\Delta=m^2(x+y)^2-xyq^2.$$

We then perform the gamma-matrix contractions, discard odd powers of $\ell$, carry out the momentum integration, and use the Gordon identity to isolate the Pauli structure.

I'll compress that intermediate gamma-matrix reduction rather than pretend it is a trivial line of arithmetic. The resulting expression for the finite Pauli form factor is

$$\boxed{F_2(q^2)=\frac{\alpha}{\pi}\int_0^1dx\int_0^{1-x}dy\,\frac{m^2(x+y)(1-x-y)}{m^2(x+y)^2-xyq^2-i0}.}$$

Now set $q^2=0$:

$$F_2(0)=\frac{\alpha}{\pi}\int_0^1dx\int_0^{1-x}dy\,\frac{1-x-y}{x+y}.$$

Introduce the new variables

$$a=x+y,\qquad b=\frac{x}{x+y}.$$

Thus,

$$x=ab,\qquad y=a(1-b),$$

and the Jacobian is

$$\left|\frac{\partial(x,y)}{\partial(a,b)}\right|=a.$$

*Original diagram: the triangular Feynman-parameter integration region $x\geq 0$, $y\geq 0$, $x+y\leq 1$ transforms into a unit square in $(a,b)$ with Jacobian $a$.*

The integral becomes

$$\begin{aligned}
F_2(0)&=\frac{\alpha}{\pi}\int_0^1da\int_0^1db\,a\frac{1-a}{a}\\
&=\frac{\alpha}{\pi}\int_0^1da\int_0^1db\,(1-a)\\
&=\frac{\alpha}{\pi}\left[a-\frac{a^2}{2}\right]_0^1\\
&=\frac{\alpha}{\pi}\left(1-\frac12\right).
\end{aligned}$$

And therefore,

**Julian Schwinger, 1948**

$$\boxed{F_2(0)=\frac{\alpha}{2\pi}}$$

$$\boxed{g_e=2\left(1+\frac{\alpha}{2\pi}\right)+\mathcal O(\alpha^2)}$$

One-loop prediction for the electron g-factor: **2.002322819**.

After all that gamma-matrix algebra and multidimensional integration, the final parameter integral is essentially

$$\int_0^1(1-a)\,da=\frac12.$$

Magnificent.

Schwinger's original paper, [On Quantum-Electrodynamics and the Magnetic Moment of the Electron](https://doi.org/10.1103/PhysRev.73.416), was published on February 15, 1948. The calculation above is the modern Feynman-diagram formulation, rather than a reproduction of Schwinger's original method.

## 11.4. Where did the infinity go in Schwinger's calculation?

Here's a particularly interesting distinction.

The full vertex correction is ultraviolet divergent, but its divergence is confined to the Dirac structure proportional to $\gamma^\mu$.

The Pauli form factor $F_2(0)$ is ultraviolet and infrared finite at one loop.

The charge-related divergent part is absorbed through renormalization, whereas the anomalous magnetic moment survives as an unambiguous prediction.

We do not need to introduce an independently adjustable magnetic moment into renormalizable QED.

The measured mass and charge already determine the leading radiative correction.

---

# 12. Putting it all together: renormalized QED

We now introduce the renormalization constants

$$\begin{aligned}
\psi_0&=\sqrt{Z_2}\psi_R,\\
A_0^\mu&=\sqrt{Z_3}A_R^\mu,\\
m_0&=Z_m m_R,\\
e_0&=\mu^{\epsilon/2}\frac{Z_1}{Z_2\sqrt{Z_3}}e_R.
\end{aligned}$$

Each $Z_i$ is a perturbative series,

$$Z_i=1+\delta Z_i.$$

We can rewrite the bare Lagrangian as

$$\mathcal L_0=\mathcal L_R+\mathcal L_{\rm CT},$$

where

$$\begin{aligned}
\mathcal L_{\rm CT}={}&-\frac{\delta Z_3}{4}F_{\mu\nu}F^{\mu\nu}\\
&+\delta Z_2\bar\psi i\not\partial\psi\\
&-\delta M\,\bar\psi\psi\\
&-\mu^{\epsilon/2}e_R\delta Z_1\bar\psi\gamma^\mu\psi A_\mu,
\end{aligned}$$

with

$$\delta M=(Z_2Z_m-1)m_R.$$

The counterterms themselves have Feynman rules. Diagrammatically these are drawn as crosses on the respective propagators or vertex.

| Counterterm | Feynman rule |
|---|---|
| Fermion (solid line with cross) | $i(\delta Z_2\not p-\delta M)$ |
| Photon (wavy line with cross) | $i\delta Z_3(q^\mu q^\nu-q^2g^{\mu\nu})$ |
| Vertex (cross at vertex) | $-ie\mu^{\epsilon/2}\delta Z_1\gamma^\mu$ |

At one loop, in Feynman gauge, the ultraviolet subtraction coefficients in the modified minimal subtraction scheme ($\overline{\rm MS}$) are

$$\begin{aligned}
\delta Z_2&=-\frac{\alpha}{4\pi}C_{\rm UV},\\
\delta Z_m&=-\frac{3\alpha}{4\pi}C_{\rm UV},\\
\delta Z_3&=-\frac{\alpha}{3\pi}C_{\rm UV},\\
\delta Z_1&=-\frac{\alpha}{4\pi}C_{\rm UV}.
\end{aligned}$$

The combination of each ordinary loop diagram and its appropriate counterterm is ultraviolet finite.

Notice something curious:

$$\boxed{Z_1=Z_2.}$$

Coincidence? No.

## 12.1. The Ward–Takahashi identity

Gauge invariance implies the exact relation

$$\boxed{q_\mu\Gamma^\mu(p+q,p)=S^{-1}_{\rm red}(p+q)-S^{-1}_{\rm red}(p),}$$

where we've stripped the conventional propagator factor of $i$ so that

$$S^{-1}_{\rm red}(p)=\not p-m-\Sigma(p).$$

In the limit $q\to0$,

$$\Gamma^\mu(p,p)=\gamma^\mu-\frac{\partial\Sigma(p)}{\partial p_\mu}.$$

The divergence of the vertex is therefore tied directly to the momentum-dependent divergence of the electron self-energy.

Consequently,

$$Z_1=Z_2$$

to all orders in perturbative QED.

And the charge renormalization reduces to

$$\boxed{e_0=\mu^{\epsilon/2}Z_3^{-1/2}e_R.}$$

The running of electric charge is therefore governed by photon field renormalization.

This is why vacuum polarization led us directly to the QED beta function.

One caveat: massless photons also generate *infrared* divergences associated with arbitrarily soft radiation. These are distinct from the ultraviolet infinities we've been renormalizing. In suitable measurable inclusive scattering rates, the infrared divergences cancel between virtual corrections and real soft-photon emission.

---

# 13. Why $4-\epsilon$ dimensions are more than a clever trick

This is the part that connects to your comments about effective field theories.

In four spacetime dimensions, QED's electric charge is dimensionless in natural units.

In arbitrary dimension $d$, the canonical mass dimensions of the fields are

$$[A_\mu]=\frac{d-2}{2},$$

$$[\psi]=\frac{d-1}{2}.$$

Since the Lagrangian density has mass dimension $d$, the interaction

$$e\bar\psi\gamma^\mu\psi A_\mu$$

requires

$$[e]=\frac{4-d}{2}.$$

Hence,

$$\boxed{d=4-\epsilon\quad\Longrightarrow\quad[e]=\frac\epsilon2.}$$

That's why we kept introducing factors of $\mu^{\epsilon/2}$ at interaction vertices.

The coupling is classically dimensionless in precisely four dimensions.

In $4-\epsilon$ dimensions, the beta function contains an additional contribution from classical dimensional scaling:

$$\boxed{\beta_d(e)=-\frac\epsilon2e+\frac{e^3}{12\pi^2}+\mathcal O(e^5).}$$

Or,

$$\boxed{\beta_d(\alpha)=-\epsilon\alpha+\frac{2\alpha^2}{3\pi}+\mathcal O(\alpha^3).}$$

Now something extraordinary happens.

Set the beta function equal to zero:

$$-\epsilon\alpha_*+\frac{2\alpha_*^2}{3\pi}=0.$$

Besides the trivial fixed point $\alpha_*=0$, we obtain the perturbative fixed point

$$\boxed{\alpha_*=\frac{3\pi}{2}\epsilon+\mathcal O(\epsilon^2).}$$

**Renormalization-group fixed points.** The original interactive graph plotted the parabola $\beta_d(\alpha)=-\epsilon\alpha+2\alpha^2/(3\pi)$ for adjustable $\epsilon$ between 0 and 0.2. At $\epsilon=0.1$, for example, $d=3.9$ and $\alpha_*\approx0.4712$. This is a one-loop illustration for one Dirac species in massless QED. Quantitative perturbative reliability requires sufficiently small $\epsilon$ and coupling.

By changing the dimension, we've changed the qualitative structure of the renormalization-group flow.

This illustrates two distinct uses of the same mathematics:

| Dimensional regularization | Wilsonian epsilon expansion |
|---|---|
| Regulates divergent integrals | Investigates theories near a critical dimension |
| Subtracts ultraviolet poles | Finds and studies RG fixed points |
| Takes $\epsilon\to0$ | Retains nonzero $\epsilon$ for perturbative analysis |
| Computes renormalized observables | Studies scaling and universality |

We aren't claiming that our physical spacetime literally has 3.9 dimensions. However, analytic continuation in dimension reveals relationships between dimensionality, symmetry, scaling, and the behavior of interactions.

That is an enormously powerful idea.

---

# 14. The effective field theory perspective

From the modern Wilsonian point of view, we can write a low-energy Lagrangian schematically as

$$\boxed{\mathcal L_{\rm EFT}=\mathcal L_{\rm QED}+\sum_{n>4}\frac{c_n}{\Lambda^{n-4}}\mathcal O_n.}$$

Here $\Lambda$ represents some high-energy scale, and $\mathcal O_n$ is an operator of mass dimension $n$.

Interestingly, the anomalous magnetic moment itself can be represented through an effective Pauli interaction:

$$\Delta\mathcal L_{\rm Pauli}=-\frac{eF_2(0)}{4m}\bar\psi\sigma^{\mu\nu}\psi F_{\mu\nu}.$$

Substitute Schwinger's result,

$$\boxed{\Delta\mathcal L_{\rm Pauli}=-\frac{e\alpha}{8\pi m}\bar\psi\sigma^{\mu\nu}\psi F_{\mu\nu}.}$$

This is a dimension-five operator.

It wasn't explicitly present in the fundamental renormalizable QED Lagrangian, but its coefficient emerges from the finite quantum loop correction when describing the low-momentum electromagnetic response of the electron.

We have effectively summarized the consequences of a complicated virtual quantum process in a local interaction operator.

That's the spirit of effective field theory.

---

# 15. Three equations worth remembering

If we were to make a little notecard summarizing the entire Sunday-morning journey, I would put these three equations on it.

**Dimensional regularization**

$$\boxed{\Gamma\left(\frac\epsilon2\right)=\frac2\epsilon-\gamma_E+\cdots}$$

The ultraviolet infinity is isolated as a pole.

**Schwinger's anomalous magnetic moment**

$$\boxed{\frac{g-2}{2}=\frac{\alpha}{2\pi}+\cdots}$$

The finite vertex correction produces a new, experimentally testable prediction.

**One-loop QED beta function**

$$\boxed{\mu\frac{d\alpha}{d\mu}=\frac{2\alpha^2}{3\pi}+\cdots}$$

The interaction strength depends on the energy scale at which we describe it.

All three emerge from the mathematical machinery of loop calculations. They are different results, but deeply connected.

## Further reading

For continuing at the level you're looking for:

| Text | Where to concentrate |
|---|---|
| Griffiths, *Introduction to Elementary Particles* | Chapters 6–7: Feynman calculus and QED (second edition) |
| Halzen & Martin, *Quarks and Leptons* | Chapter 7: Loops and renormalization |
| Peskin & Schroeder, *An Introduction to Quantum Field Theory* | Chapter 6: Radiative corrections; Chapters 10 and 12: Renormalization and RG |
| Schwinger, 1948 | [Original magnetic moment paper](https://doi.org/10.1103/PhysRev.73.416) |
| Schwinger, 1949 | [Vacuum Polarization and Self-Energy](https://doi.org/10.1103/PhysRev.75.651) |

I've used a modern dimensional-regularization treatment rather than following either Griffiths or Halzen and Martin line for line. The main calculation I've compressed is the intermediate gamma-matrix reduction of the one-loop vertex into its Dirac and Pauli form factors. That would make an excellent standalone calculation with every tensor contraction explicitly written out.

What I find especially beautiful about all this, given your earlier observation about numerical physics, is that after starting with the Dirac Lagrangian, introducing integrals over arbitrarily high four-momenta, encountering divergent expressions, analytically continuing the number of dimensions, and imposing physical renormalization conditions, we can ultimately arrive at something as simple as

$$\boxed{\frac{\alpha}{2\pi}.}$$

And nature agrees with that leading prediction remarkably well.

Not bad for a little Sunday-morning curiosity. ; )
