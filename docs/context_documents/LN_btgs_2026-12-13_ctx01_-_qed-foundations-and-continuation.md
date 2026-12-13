*BEGIN: Context Document Header*

# CONTEXT DOCUMENT — Continuation

## Project

**Name:**  Back to Grad School (`btgs`, provisional marker)

**Description:**  A curiosity-driven return to graduate physics, initially QED, with explicit mathematical derivations and physical interpretation. Preserve learning progress and reusable educational materials across chats.

---

## Continuation Metadata

**Prepared at:**  1797184203_2026-12-13T10:50:03-0700

**IANA timezone:**  America/Denver (Utah; UTC−07:00 on this date)

**Continued from chat:**  Exact chat title not available in current context. Origin: Sunday, 2026-12-13 discussion beginning with curiosity about QED infinities and Schwinger's result. Confirm the actual title with Dave when convenient; don't invent it.

**Also involving:**
- Natural units and dimensional algebra
- Quantum phase, rotation, symmetry, and uncertainty
- Equivalence principle and soft-graviton argument
- Dyson series and foundations of Feynman diagrams
- Separate visualization programming project (uGTgtdD kamMA)

---

## Author / Source

**User (GitHub):**  @bballdave025

**User (ChatGPT):**  Dave

---

## Intent for This Context

Resume the physics lessons without repeating the overview or losing the questions, connections, and conventions accumulated on 2026-12-13. Continue from physical intuition through first-principles derivations toward QED and renormalization.

## Usage Instructions

- Treat this as authoritative project state, not an infallible physics reference.
- Read the linked discussion files as needed; don't merely repeat a textbook list of formulas.
- Continue with minimal unnecessary re-derivation; deliberate reconstruction of physics is the point of the lessons.
- Keep the visualization implementation separate from the main physics learning thread.

*ENDOF: Context Document Header*

## 1. Learning contract

Dave has graduate physics training, with about 15 years since the relevant particle physics courses. He recognizes sophisticated formulas (including slash notation) but does not necessarily recall definitions or derivations. Start with a motivating big-picture preview, then ask what physical phenomenon or problem motivates each equation, derive it explicitly, calculate, and reconnect to the preview. Don't apologize for the initial overview; Dave explicitly said it was motivating and the right strategy. He appreciates what becomes clear and goes straight to remaining ambiguities. Physics for curiosity, not test memorization. No rush; don't bury a new idea under a wall of follow-on results when he's reading incrementally.

Use natural-unit notation honestly: distinguish physical quantities from numerical values. Dave favors explicit named units and operational wording; preserve his samekh (ס, light-second length) and mem (מ, light-travel time of one meter) conventions. Use tensors, gamma matrices, integrals, figures where useful. Credit SCHWINGER, TOMONAGA, FEYNMAN, DYSON and others accurately. Do not conflate the spin, complex phase, or spatial rotation parameter.

## 2. Material and current state

- [Lesson 0, motivating overview](../discussion/qed-renormalization-sunday-overview.md): Schwinger confirmed by Dave as the remembered equation, $(g-2)/2=\alpha/(2\pi)+O(\alpha^2)$. ABC toy model is three distinct scalar fields, not photon/electron/positron. Real QED comes later. The overview is a map, not a fully completed calculation.
- [Consolidated follow-up discussion](../discussion/2026-12-13_qed-foundations-discussion.md): natural units, quantum phase, rotation, Lorentz covariance, electric normalization, equivalence principle, rotor uncertainty and S-matrix. Dave particularly reports that the phase relationships now make conceptual sense, while QFT gauge/phase invariance was previously foggy.
- [Visualization handoff](../discussion/qed-natural-units-visualization-handoff.md) and [HTML](../discussion/qed-natural-units-visualizations.html): original 28-panel gallery and programming prompt. Preserve originals. Later figures are not included in that gallery; add separately if asked.

## 3. Main thread and immediate next steps

1. When Dave returns, allow him to finish any remaining questions about natural units, phase, spin, and the rotation/uncertainty discussion; avoid forcing a jump to QED.
2. Candidate next substantive lesson (proposed, not yet approved as exclusive next step): derive the S-matrix from ordinary time evolution: time-independent Schrödinger evolution → interaction picture → time-dependent Hamiltonian → time ordering → Dyson series → Wick contractions → tree diagrams. Use explicit low-order examples; explain external states, why integrals appear, and how propagators arise from two-point functions. Distinguish expansion order from loop count.
3. Return to Griffiths' ABC toy model and the meaning of fields, particle/antiparticle, vertices, propagators, decay width $\Gamma$ and lifetime $\tau=\hbar/\Gamma$. Dave specifically did not remember the lifetime relation; derive its physical meaning from exponential survival and energy width. Then tree-level QED (electron–muon scattering), tensor traces, spin averages and cross sections.
4. Walk through scalar one-loop integral, power counting and dimensional regularization (state whether $d=4-\epsilon$ or $4-2\epsilon$), mass/field/charge counterterms, Ward identity, vacuum polarization and beta function. Separate renormalization scheme from physics and UV from IR. Explicitly derive the gamma algebra and Pauli projection that were compressed in the overview. Recover Dirac $g=2$ first, then Schwinger's correction.
5. Keep optional excursions available: generators and uncertainty, Weinberg spin-2 universality, effective field theory and epsilon expansion. Distinguish definitions from symmetry consequences and empirical claims. These need not delay the main QED thread unless Dave chooses.

## 4. Repository / execution state

Requested target: `bballdave025/back-to-grad-school` (owner inferred from source repo; confirm on creation). GitHub connector inspected actual `dwb-ip-notes/auxiliaries/template_ctx_doc_README.md` on main. It has existing-repo file write actions but no create-repository action. No remote repository created and no existing repo modified during this checkpoint. Local bootstrap package includes README, docs/discussion, docs/context_documents, and the three original artifacts. No license or public/private setting was chosen. Exact title of current chat unknown. Do not add unrelated personal matters to the repository. Once Dave creates the repository, inspect it and use its actual default branch, then commit the package with verification. Do not overwrite existing files without inspecting them.

## 5. Source notes and open issues

- Original lesson material is not fully independently verified. Audit the vacuum-polarization tensor/sign convention, loop diagram labels, counterterm signs, and gamma algebra during explicit derivations. Do not silently change archived files.
- The relationship $E=\hbar\omega$ involves angular frequency, not angular momentum; spin has its own transformation generator. A common phase is unobservable without reference; relative phase is physical. Lorentz phase invariance, global U(1), and local gauge invariance are distinct.
- The uncertainty relation for a rotor has domain/periodicity subtleties. No universal positive lower bound for ordinary branch-angle standard deviation times angular momentum standard deviation. Circular and estimation variants resolve different questions.
- Weinberg's soft spin-2 argument assumes a consistent Lorentz-invariant S-matrix, massless helicity-2 exchange and interacting species; it is not an independent proof of all versions of the equivalence principle or a complete quantum gravity theory.
- Exact transcript not included; original files plus consolidated notes retain the useful physics and questions. Later widget source reconstructions remain a follow-up, not completed.

## 6. Checkpoint rule

Before stopping or approaching a long-chat limit, record what has actually been derived, questions in Dave's words, conventions, artifact paths and next step. Use a fresh dated LN and a PCDP when needed.
