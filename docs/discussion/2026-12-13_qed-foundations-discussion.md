# QED foundations — Sunday, 2026-12-13

Consolidated working notes (not a verbatim transcript). Read alongside the original [motivating overview](qed-renormalization-sunday-overview.md). The goal is to preserve useful ideas and questions, not to pretend that every result has already been derived or checked independently. Follow the [LN](../context_documents/LN_btgs_2026-12-13_ctx01_-_qed-foundations-and-continuation.md) for continuation.

## 0. Motivation and method

Dave asked about the infamous infinities in QED/QFT, zero-loop and one-loop Feynman diagrams, the elegant result of SCHWINGER, beta functions, and $4-\epsilon$ dimensional regularization. He confirmed the result was

$$a_e=(g_e-2)/2=\alpha/(2\pi)+O(\alpha^2).$$

The preview was valuable and exciting. Dave wants the big picture first, then conceptual ownership: why each equation is wanted, what the physics is, and how one could reconstruct the derivation. The relevant graduate coursework was about fifteen years ago. Don't assume he remembers even such familiar relationships as $\tau=\hbar/\Gamma$. Derive that from exponential decay when returning to ABC theory. He appreciates explicit tensor equations, sketches, and interactive illustrations. Questions signal curiosity, not dissatisfaction. Texts: David J. GRIFFITHS, *Introduction to Elementary Particles* (ABC spinless toy theory); HALZEN and MARTIN, *Quarks and Leptons*, chapter 7; PESKIN and SCHROEDER, *An Introduction to Quantum Field Theory*. John David JACKSON is the author of *Classical Electrodynamics*. Verify edition-dependent chapter numbering.

ABC fields are three distinct hypothetical scalar fields, not the electron, positron and photon. Dave correctly wondered whether electron and positron need different fields: in QED one Dirac field describes both; arrows represent fermion-number flow and must not be interpreted as literal backwards-time classical trajectories. Explain later. Schwinger's correction is a deviation of the gyromagnetic factor $g$ from the tree-level Dirac prediction of 2, not a correction to $\alpha$ itself. The latter is a separate running-coupling question.

## 1. Natural units: physical quantities and numerical values

A physical quantity is the product of its numerical value and a chosen unit. $c$ and $\hbar$ are physically different constants; a notation such as $\{c\}_{U}=\{\hbar\}_{U}=1$ is safer for teaching than bare $c=\hbar=1$. Triple equals does not fix the dimensional issue. Equality is a symmetric binary relation (exactly two arguments); addition a commutative binary operation. In reduced natural-unit algebra factors of either constant may disappear consistently, but restoring SI requires tracking the dimensions of the intended observable. For example $\hbar/c$ has dimensions of mass times length, not the dimensionless identity. $\bar\lambda_C=\hbar/(mc)$ becomes $1/m$ in natural-unit notation, not reciprocal kilograms interpreted as meters.

Dave's operational definitions:

- samekh (ס) = the length light travels in one second; $c=\text{samekh}/(1\,\mathrm{s})$.
- mem (מ) = the time light takes to travel one meter; $c=(1\,\mathrm{m})/\text{mem}$.

$c$ supplies the unit equivalence; the Minkowski metric supplies distinct spacetime geometry. Setting $c=1$ does not change the metric signature. With signature $(+---)$ the invariant interval is $c^2dt^2-d\mathbf{x}^2$.

Choose any positive energy unit $\mathcal E$. The related units (radians dimensionless but explicitly named) are

$$\mathcal R=1\,\mathrm{rad},\quad \mathcal T=\hbar/\mathcal E,\quad \mathcal L=c\mathcal T,\quad \mathcal A=1/\mathcal T,\quad \mathcal K=1/\mathcal L,\quad \mathcal P=\mathcal E/c,\quad \mathcal M=\mathcal E/c^2.$$

$$c=\mathcal L/\mathcal T=\mathcal E/\mathcal P=\mathcal A/\mathcal K,\qquad \hbar=\mathcal E/\mathcal A=\mathcal P/\mathcal K=\mathcal E\mathcal T.$$

$\mathcal R=\mathcal A\mathcal T=\mathcal K\mathcal L$ when the angular unit is tracked. These are relationships between units, not assertions that all particles obey $E=pc$ or $\omega=ck$.

| Unit | Operational meaning | eV-anchored value |
|---|---|---|
| E | Energy scale, or the energy of a photon with angular frequency A | 1 eV |
| T | Duration for a 1 eV energy difference to cause 1 radian relative phase change | 6.58212e-16 s |
| L | Light-travel distance in T | 1.97327e-7 m |
| A | Temporal phase variation by 1 radian per T | 1.51927e15 rad/s |
| K | Spatial phase variation by 1 radian per L | 5.06773e6 rad/m |
| P | Momentum of a plane wave with wave number K | 1 eV/c = 5.34429e-28 kg m/s |
| M | Mass with rest energy E | 1 eV/c² = 1.78266e-36 kg |
| R | Arc length equals radius | 1 rad |

The radian is geometrically natural: $\theta=s/r$. One radian is not a full period. $h=2\pi\hbar$. $k=2\pi/\lambda$ is the angular wave number; $\mathbf k$ is the wavevector.

There is still one independent mechanical scale after fixing $c$ and $\hbar$ to unit numerical values. If T is chosen to be the second, L is samekh and E is $\hbar/(1\,\mathrm{s})$. If L is chosen to be the meter, T is mem and E is $\hbar c/(1\,\mathrm m)$. In any other system, $\mathcal L/(1\,\mathrm m)=\mathcal T/\text{mem}$. L cannot literally equal mem because one is length and one duration. Dave wanted this equivalence resolved explicitly. The poster mapping E/P, A/K, T/L is especially satisfying; make arrow directions explicit: P→E and K→A multiply by c, T→L multiplies by c; reverse divide. A→E and K→P multiply by hbar; reverse divide. T↔A and L↔K are reciprocals (one radian in numerator). Changing anchor changes values, not structure.

Example of restoring units: $t=7\mathcal T=7(6.582119569\times10^{-16}\,\mathrm s)\approx4.60748\times10^{-15}\,\mathrm s$. The second emerges as the unit, not necessarily numerical coefficient 1. $\hbar c\approx197.327\,\mathrm{MeV\,fm}$. For a given scale the dimensional analysis is exact; rounded numerical values are approximations.

## 2. Voltage, charge, and the fine-structure constant

$\Delta U=q\Delta V$. With E chosen to be one eV and Q chosen to be the elementary charge e, V = E/Q = one volt. Dave felt this contrived: it just undoes the definition $1\,\mathrm{eV}=e(1\,\mathrm V)$. Likewise one could contrive T = one second by choosing E = hbar/(1 s). Neither coincidence is an independent discovery about nature.

Electromagnetic normalization is independent of the purely mechanical unit conventions. SI $\alpha=e^2/(4\pi\epsilon_0\hbar c)$. Standard rationalized Heaviside–Lorentz normalization uses Q_HL = sqrt($\epsilon_0\hbar c$), making $e_{HL}=\sqrt{4\pi\alpha}\approx0.302822$, and with one eV energy anchor the potential unit is approximately 0.302822 V. Coulomb-energy-based alternative: require two charges $q_*$ at separation L to have electrostatic energy E. Then

$$q_*^2=4\pi\epsilon_0\mathcal E\mathcal L=4\pi\epsilon_0\hbar c,\qquad e/q_*=\sqrt\alpha,$$

and V_* = E/q_* = sqrt(alpha) volts, about 0.08542 V. This is the Planck charge convention, still dependent on the electromagnetic normalization. The ratio is physical. At a specified scale alpha and Schwinger's g correction are dimensionless, unaffected by unit choices. Running alpha with physical scale is a different issue from changing units.

## 3. Phase, frequency, momentum and generators

For an energy eigenstate $H|\psi\rangle=E|\psi\rangle$, Schrödinger evolution yields $|\psi(t)\rangle=e^{-iEt/\hbar}|\psi(0)\rangle$. “Accumulate one radian” means the amplitude's complex phase rotates by one radian, not energy consumption, particle motion, or literal spinning. A global common phase is unobservable; relative phases of different energy components evolve with $(E_2-E_1)/\hbar$ and can be observed through interference. The most operational definition of the energy unit is the energy difference causing one radian of relative phase change per chosen duration. A photon gives another example $E=\hbar\omega$.

Spatial plane wave $e^{ipx/\hbar}$: phase advances by one radian per $\hbar/p$. For $E,p>0$, temporal phase rotates clockwise, spatial wave phase counterclockwise in the complex plane using these conventions. Jake's observation that angular frequency is quantized is appropriate when energy is discrete; distinguish oscillator frequency $\omega_0$, eigenstate phase frequency $E_n/\hbar$, and transition frequency $(E_n-E_m)/\hbar$. Free-particle spectra can be continuous.

Could $E=a\omega$, $p=bk$ have independent coefficients? They share dimensions, but Lorentz covariance constrains them. For a boost along x, $E'/c=\gamma(E/c-\beta p_x)$ and $\omega'/c=\gamma(\omega/c-\beta k_x)$. If both are universal linear relations in all frames, substitution and cancellation gives $\beta(a-b)k_x=0$, so $a=b=\hbar$. The wave four-vector follows from scalar phase. The assumptions matter; this is not a derivation of the numerical value of hbar. Use $p^\mu=\hbar k^\mu$ and $p\cdot x=Et-\mathbf p\cdot\mathbf x$ (with time coordinate ct and temporal momentum E/c), so the plane wave is $e^{-ip\cdot x/\hbar}$. Distinguish Lorentz invariance of this phase, global common phase invariance, and local electromagnetic gauge invariance.

For a transformation parameter $\xi$ and generator G, $U(\xi)=\exp(-i\xi G/\hbar)$: time translations H, active spatial translations P, spatial rotations J. Each product $\xi G$ has dimensions of action. The phase statement directly applies to generator eigenstates, not every arbitrary state. The unitary group description organizes physical consequences of universal hbar; dimensional analysis by itself cannot prove that universality. Action-phase conversion also underlies $e^{iS/\hbar}$.

Dave's guess about phase was spin. For spin-1/2, $S_z=\hbar\sigma_z/2$ and $U_z(\theta)=\operatorname{diag}(e^{-i\theta/2},e^{i\theta/2})$. A spatial rotation by 2pi changes the spinor sign; 4pi restores it. The sign is detectable in an interference experiment with a suitable reference, not as a global phase in isolation. A physical spin rotation and ordinary temporal phase evolution are distinct. A magnetic Hamiltonian $H=-\boldsymbol\mu\cdot\mathbf B$ ties them together; $\boldsymbol\mu=g(q/2m)\mathbf S$. Derive Dirac g=2 before Schwinger.

## 4. Gravitational/inertial mass analogue

Newtonian dynamics permits independent inertial mass $m_i$ and passive gravitational mass $m_g$: $a=-(m_g/m_i)\nabla\Phi$. Galilean symmetry alone doesn't prohibit unequal ratios. Transforming free Lagrangian $m_i\dot x^2/2$ via $x=X+at^2/2$ and dropping total derivatives gives $m_i\dot X^2/2-m_i a X$. A uniform gravitational potential gives $m_i\dot X^2/2-m_g gX$. Requiring a single accelerating frame to match all species forces universal $m_g/m_i$, normalized to one. This assumption is stronger than ordinary Galilean symmetry.

Quantum Hamiltonian $H=p^2/(2m_i)+m_g gx$ gives Ehrenfest $d^2\langle x\rangle/dt^2=-(m_g/m_i)g$. Gaussian dispersion still depends on $m_i$ separately: $\sigma_x(t)=\sigma_0\sqrt{1+(\hbar t/(2m_i\sigma_0^2))^2}$ for initially uncorrelated minimum-uncertainty packets. Equal acceleration doesn't imply equal quantum spreading. Transforming the wavefunction to an accelerating frame requires a mass-dependent phase; derive explicitly if asked.

GR starting with universal minimal coupling to a metric: $S=-mc^2\int d\tau$; weak field $g_{00}\simeq1+2\Phi/c^2$, slow motion. Expanding $d\tau/dt\simeq1+\Phi/c^2-v^2/(2c^2)$ gives $L=-mc^2+mv^2/2-m\Phi$. One parameter produces both Newtonian masses. This assumes universal metric coupling; general covariance alone is insufficient.

Closest symmetry argument: Steven WEINBERG, [Photons and Gravitons in S-Matrix Theory (1964)](https://doi.org/10.1103/PhysRev.135.B1049). For soft photon emission the leading factor is $\sum_i\eta_i e_i p_i\cdot\epsilon/(p_i\cdot q)$ with incoming eta=-1, outgoing +1. Polarization gauge shift $\epsilon\to\epsilon+\lambda q$ requires $\sum_i\eta_i e_i=0$: charge conservation. For soft graviton emission, $\sum_i\eta_i\kappa_i p_i^\mu p_i^\nu\epsilon_{\mu\nu}/(p_i\cdot q)$. Shift by $q_\mu\xi_\nu+q_\nu\xi_\mu$ requires $\sum_i\eta_i\kappa_i p_i^\nu=0$. Four-momentum conservation for elastic scattering of species A,B then gives $(\kappa_A-\kappa_B)(p'_A-p_A)=0$, so equal couplings for interacting species with nonzero transfer. Conditional on Lorentz-consistent S-matrix, massless spin-2 and leading soft-factor assumptions. This is very close in structure to the hbar Lorentz argument; no proof of all equivalence-principle formulations, no full quantum gravity theory. Gravity couples to energy-momentum, not just mass. See also Zych and Brukner, [Quantum formulation of the Einstein equivalence principle (2018)](https://doi.org/10.1038/s41567-018-0197-6): operator mass-energy equality, including off-diagonal matrix elements that eigenstate-only tests miss.

Adding G fixes the remaining mechanical scale (with conventional normalizations): Planck length sqrt(hbar G/c³), time sqrt(hbar G/c⁵), mass sqrt(hbar c/G), energy sqrt(hbar c⁵/G). Keep the three physical constants distinct even though their Planck-unit numerical values are all 1.

## 5. Angle–angular momentum uncertainty

Dave asked for a nondegenerate Heisenberg relation analogous to p–x. Separate rotor angular position, intrinsic spin, complex phase, and applied rotation parameter. For scalar periodic ring wavefunctions, $J_z=-i\hbar\partial_\theta$, eigenfunctions $e^{in\theta}/\sqrt{2\pi}$, eigenvalues $n\hbar$. Uniform angular probability gives ordinary branch-angle standard deviation pi/sqrt(3) but exact angular momentum: product zero. The formal local commutator $[\theta,J_z]=i\hbar I$ fails to apply globally because multiplying by the branch-angle coordinate violates the periodic derivative operator domain.

For normalized periodic wavefunction on [-pi,pi), Cauchy–Schwarz and integration by parts yield

$$\Delta\theta\,\Delta J_z\ge\frac\hbar2|1-2\pi|\psi(\pi)|^2|.$$

Derivation: imaginary part of $\langle\theta\psi,J_z\psi\rangle$ equals $-\hbar/2\int\theta\,\partial_\theta|\psi|^2 d\theta$, integrate by parts. Endpoint term yields the correction. Localized far from cut recovers usual bound approximately. For exact angular eigenstate of momentum, RHS zero. Circular observables avoid the cut: U=e^{i theta}, [J_z,U]=hbar U, so U|n>=|n+1>. Let C=cos theta, S=sin theta, R=|<U>|. Commutators [J_z,C]=i hbar S and [J_z,S]=-i hbar C. Sum squared Robertson inequalities:

$$(\Delta J_z)^2(1-R^2)\ge\frac{\hbar^2}{4}R^2.$$

The Holevo angular variance is $R^{-2}-1$ and yields $\Delta J_z\sqrt{R^{-2}-1}\ge\hbar/2$ for R>0. At R=0 the product can be undefined; use the original circular inequality. R is directional concentration, not a complete measure of all multimodal angular distributions. Fourier series $\psi(\theta)=\sum_n c_n e^{in\theta}/\sqrt{2\pi}$: coherent equal modes -N through N give angular localization with $\Delta J_z=\hbar\sqrt{N(N+1)/3}$. Localization comes from interference; broad momentum spectrum is its price.

For finite spin matrices, no canonical angle operator with [theta,S_z]=i hbar I exists: trace of a finite commutator is zero. Spin components obey $\Delta S_x\Delta S_y\ge\hbar|\langle S_z\rangle|/2$. For a parameterized pure probe $U(\xi)|\psi\rangle$, the fidelity expansion is $1-\xi^2(\Delta G)^2/\hbar^2+\cdots$ (fourth-order remainder requires adequate finite moments). Quantum Fisher information $4(\Delta G)^2/\hbar^2$ leads to estimator standard deviation bound $\Delta\xi_{est}\Delta G\ge\hbar/(2\sqrt N)$ for N independent probes and locally unbiased estimation under the usual conditions. Distinct from simultaneous observable uncertainty; applies to applied spin rotations. Ordinary time-energy uncertainty likewise needs careful formulation, since time is ordinarily a parameter, not a canonical observable.

## 6. S-matrix and the next bridge to Feynman diagrams

Dave asked if S-matrix is SCHWINGER's formalism versus FEYNMAN's diagrams. WHEELER (1937) and HEISENBERG (1943) developed S-matrix ideas; DYSON unified TOMONAGA/SCHWINGER operator approaches and FEYNMAN diagrammatic approaches. Nobel 1965 awarded to TOMONAGA, SCHWINGER, FEYNMAN; DYSON was not a laureate. Dave explicitly values giving DYSON and TOMONAGA due credit. References: DYSON, [The Radiation Theories of Tomonaga, Schwinger, and Feynman](https://doi.org/10.1103/PhysRev.75.486), [The S Matrix in Quantum Electrodynamics](https://doi.org/10.1103/PhysRev.75.1736), both 1949. SCHWINGER, [On Quantum-Electrodynamics and the Magnetic Moment of the Electron](https://doi.org/10.1103/PhysRev.73.416), 1948.

The bridge proposed for the next lesson:

$$S=\mathcal T\exp[-(i/\hbar)\int H_I(t)\,dt],$$

$$S=I-\frac{i}{\hbar}\int H_I(t)dt+\frac{(-i)^2}{2!\hbar^2}\int dt_1dt_2\,\mathcal T[H_I(t_1)H_I(t_2)]+\cdots.$$

Derive rather than announce: ordinary evolution, interaction picture, time ordering from noncommuting Hamiltonians, series, Wick's theorem, contractions as propagators, external states, amplitudes $S_{fi}=\langle f|S|i\rangle$. Discuss the usual asymptotic scattering assumptions and QED infrared subtleties when appropriate. Expansion order counts vertices/coupling powers, not loops. Explain topology $L=I-V+1$ for connected diagrams. Then ABC tree and loops, then QED. We have NOT yet carried out this derivation as a full lesson.

## 7. Visualization register after the original handoff

The original 28 visualizations are in the companion Markdown/HTML. Later examples to reconstruct as needed (provisional IDs, not additions to existing gallery):

| Proposed ID | Figure | Acceptance criteria |
|---|---|---|
| X01 | eV-based six-box conversion poster / anchor selector | Correct direction of c and hbar, reciprocal relationships, second/meter/eV choices |
| X02 | Three light-travel unit pairs | meter/mem, samekh/second, L/T; scale ratios |
| X03 | Electrostatic potential | Electron accelerates toward higher potential; kinetic gain 1 eV for 1 V rise |
| X04 | Lorentz boost mixing energy-momentum and wave vector | Show conditional equality a=b |
| X05 | Three transformations, one quantum scale | Action divided by hbar; generator eigenstate caveat |
| X06 | Spinor phase slider | 0 to 4pi, sign reversal at 2pi, return at 4pi |
| X07 | Numerical natural duration converter | E=1 eV, t=7 default; SI and light distance |
| X08 | Free fall / accelerated frame | Distinguish field and frame acceleration |
| X09 | Quantum free fall | Gaussian centers vs mass-dependent spreading, adjustable gravitational ratio |
| X10 | Relativistic action → two Newtonian terms | Common m, assumptions labeled |
| X11 | Soft emission from scattering external leg | Soft limit, sum over legs |
| X12 | Angular rotor / complex phase winding | Uniform density for n eigenstate, winding sign |
| X13 | Branch cut / angle operator | One sawtooth over one period, endpoints identified |
| X14 | Circular concentration and uncertainty lower bound | R in [0,1), divergence near 1; no claim bound is tight |
| X15 | Rotor Fourier superposition | normalized density, momentum probabilities, correct ΔJ |
| X16 | TOMONAGA/SCHWINGER and FEYNMAN via DYSON | Distinct approaches to same predictions |

The classroom poster Dave particularly appreciated is X01, and the generator figure X05 prompted his angle uncertainty question. This is an inventory, not implemented code or a verbatim widget export. For the separate programming effort, use the original handoff prompt to uGTgtdD kamMA; request implementation of these additional figures only as a later milestone.

## 8. Accuracy and scope notes

Preserve original files as historical learning artifacts. Check citations against primary sources and textbook editions when expanding. Check the tensor/sign convention in the overview's vacuum-polarization and counterterm formulas before using it as a reference. The scalar bubble derivation applies a stable-pole subtraction as an example; unstable particles require appropriate complex-pole treatment. UV poles and soft/collinear IR issues are distinct. The Schwinger Pauli form factor is finite at one loop, but the full on-shell vertex has divergences. Do not treat the introductory running coupling as a complete Standard Model calculation or epsilon expansion at large epsilon as controlled. The original response compresses the vertex gamma algebra; this remains a major desired lesson.
