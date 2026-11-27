# outram-park

**OUTRAM PARK**: Open-source Unified TRAnsient Multi-Physics Advanced Reactor simulation Kit.

> ⚠️ **Research, education and verification only.** Everything in OUTRAM PARK
> is unverified unless a specific, documented verification and validation case
> shows otherwise. Not for nuclear facility operation, reactor control,
> safety-critical engineering, licensing or emergency-response decisions (see
> `outram-park-backend`'s
> [`RESPONSIBLE_USE.md`](https://github.com/theodoreOnzGit/outram-park-backend/blob/develop/RESPONSIBLE_USE.md)).

A platform for learning and research in anything related to nuclear science and
engineering: scientific knowledge turned into inspectable source code,
interactive simulations and visualisations that people can study and
challenge. This repository is the front end (simulators, teaching material and
presentations); the libraries live in
[`outram-park-backend`](https://github.com/theodoreOnzGit/outram-park-backend).

> *"Best open-source nuclear simulator suite in Singapore, JB — and some say Batam!"* 🇸🇬
> — with apologies to **Phua Chu Kang**. Said in fun, lah.

## How it started

It started with curiosity, and with simulators. The author had a keen interest
in nuclear engineering and in software engineering (Rust especially), and a
wider curiosity about many areas of science. Out of that came a simple wish:
wouldn't it be nice if knowledge were freely accessible, for the betterment of
mankind and for the fun of learning?

OUTRAM PARK is where those threads tie together, now that agentic AI is a
reality. Any simulation can be constructed; any knowledge can be visualised
effectively. OUTRAM PARK is a platform for learning and research in anything
related to nuclear science and engineering. The simulators are how the
knowledge is made tangible; the knowledge, kept open to study and challenge,
is the point (see the [Vision](#vision-scientific-knowledge-that-can-be-studied-and-challenged)).

The first simulator started as a sketch. An early concept from 2025, drawn by hand on graph
paper, titled **"Natural FHR Simulator, Mark I"**: a fluoride-salt-cooled
high-temperature reactor (FHR) you could watch and operate.

![Hand-drawn 2025 concept sketch of the Natural FHR Simulator Mark I: a pebble-bed core with control rod, graphite reflector and decay-heat removal loop; a primary salt pump labelled TUAS; an intermediate salt-to-salt heat exchanger; a helical steam generator, single-stage expansion turbine and condenser labelled TAMPINES](docs/images/fhr-simulator-mark-i-concept-2025.jpg)

Everything on that page was a question for code to answer. On the left, the
core: a pebble bed with a temperature-sensitive display, a control rod, a
graphite reflector and a decay-heat removal loop. In the middle, a primary
salt pump driving the salt through an intermediate salt-to-salt heat
exchanger. On the right, a helical steam generator feeding a single-stage
expansion turbine and a condenser. The sketch is honest about what it left
out: "no HP, LP turbine for simplicity", and a primary pump that "really has
parallel but simplify".

Two labels on it already name the pieces that would carry the idea: **TUAS**
under the salt loops, and **TAMPINES** under the steam side. Both are crates in
[`outram-park-backend`](https://github.com/theodoreOnzGit/outram-park-backend)
today (`tuas_boussinesq_solver` and `tampines`), and the rest of OUTRAM PARK
grew around them.

## Why the names: Singapore's MRT

Nuclear science codes often carry names chosen for their familiarity. At Idaho
National Laboratory many are named after animals: the MOOSE framework (the
Multiphysics Object-Oriented Simulation Environment), BISON for fuel
performance, Griffin for reactor physics, Pronghorn for coarse-mesh
thermal-hydraulics.[^inl] Some are acronyms that read like people's names:
STACY, the Source Term Analysis Code System for fission-product release from
HTR fuel,[^stacy] and SAM, Argonne's System Analysis Module for advanced
non-light-water reactors.[^sam] Some are food: SCONE, Cambridge's Stochastic
Calculator Of Neutron transport Equation.[^scone]

The author wanted names that were familiar and uniquely Singaporean. The first
ideas were food and drink: Cheng Teng, Teh O, Teh C (one survives, in
[`teh-o-prke`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/teh-o-prke)). After some discussion with his supervisor,
he agreed that a naming system for codes should be a little more professional.
So came **TUAS**,[^tuas] and with it the convention: name the codes after
places in Singapore, so that people would know they were made in Singapore.
(And, jokingly, as the best open-source nuclear science simulators in
Singapore, JB, and some say Batam.)

Thereafter the codes were named after MRT stations and other places in
Singapore. The convention carries a wish: that learning about nuclear science
should be as accessible and affordable as taking the MRT, and that the fear
and mystery around nuclear science will fade and give way to knowledge. The
convention spread beyond the author's own codes: his colleague Than Yan Ren
named his reactor simulator **BEDOK**,[^bedok] now translated here as
[`bedok`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/bedok). The rest was history. Today each station names a
domain of the ecosystem ([`docs/ecosystem-naming.md`](https://github.com/theodoreOnzGit/outram-park-backend/blob/develop/docs/ecosystem-naming.md)).

[^inl]: Idaho National Laboratory, NCRC code descriptions,
    <https://inl.gov/ncrc/code-descriptions/>; MOOSE applications list,
    <https://mooseframework.inl.gov/help/inl/applications.html>. No source was
    found stating why INL chose animal names; the pattern is observed, not a
    documented policy.
[^stacy]: STACY (Source Term Analysis Code System), OECD NEA Data Bank
    package IAEA1439, <https://oecd-nea.org/tools/abstract/detail/iaea1439/>;
    RSICC abstract, <https://rsicc-docs.ornl.gov/abstract/S/STACY--00.html>.
[^sam]: R. Hu et al., "SAM: A Modern System Code for Advanced Non-LWR Safety
    Analysis", *Nuclear Technology* 211(9) (2025),
    <https://www.ornl.gov/publication/sam-modern-system-code-advanced-non-lwr-safety-analysis>;
    Argonne National Laboratory, System Analysis Module,
    <https://www.anl.gov/nse/system-analysis-module>.
[^scone]: SCONE (Stochastic Calculator Of Neutron transport Equation),
    University of Cambridge, MIT licence, <https://github.com/CambridgeNuclear/SCONE>;
    documentation <https://scone.readthedocs.io/en/latest/>.
[^tuas]: T. K. C. Ong, S. Xiao, P. F. Peterson, "An open-source Thermo-hydraulic
    Uniphase Advection and Convection Solver for Salt Flows (TUAS)",
    *International Journal of Advanced Nuclear Reactor Design and Technology*
    (2025), <https://doi.org/10.1016/j.jandt.2025.03.006>.
[^bedok]: Y. R. Than, S. Xiao, "BEDOK: An In-House Numerical Reactor Simulator
    Effort in Singapore", *Energy Engineering* 123(9) (2026),
    <https://doi.org/10.32604/ee.2026.082487>.

## What the crates do

Each crate handles a piece of physics, or the tooling that presents it. They
come in three kinds.

**Ports** of established codes, translated into Rust so that each routine can
be read beside its upstream:

- BEDOK, from Than Yan Ren's MATLAB reactor simulator ([`bedok`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/bedok)).
- NJOY2016's nuclear-data processing ([`njoy-outram-park-fork`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/njoy-outram-park-fork)).
- OpenMC's Monte Carlo transport, as OutramMC ([`outram-mc-libs`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/outram-mc-libs)).
- OpenFOAM and GeN-Foam's finite-volume CFD and multiphysics (the `outram-foam-*` crates).
- MOOSE and PRISMS structural mechanics ([`farrer-park`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/farrer-park)).

And so on: CoolProp, DWSIM, LIGGGHTS, OFFBEAT, PFLOTRAN, Thermochimica, ONIX,
Moltres, FLEXPART ([`changi`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/changi)), cfMesh, Blender's mesh
authoring ([`outram-blender`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/outram-blender)), the GNU Scientific
Library ([`petir`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/petir)), RAVEN ([`raffles`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/raffles)), CYCLUS
([`kaki-bukit`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/kaki-bukit)), RustBCA ([`kembangan`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/kembangan))
and MPICH ([`outram-park-mpi`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/outram-park-mpi)).

**Original, hand-coded Rust**, written by the maintainer before agentic AI:

- the TUAS family, starting with
  [`tuas_boussinesq_solver`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/tuas_boussinesq_solver);
- [`teh-o-prke`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/teh-o-prke), point reactor kinetics;
- [`boon-lay`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/boon-lay) (it stuck with the old naming convention);
- the chemical-engineering process simulator built during the maintainer's PhD,
  [`chem-eng-real-time-process-control-simulator`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/chem-eng-real-time-process-control-simulator).

**New, agentic crates**, created with AI agents for OUTRAM PARK:

- [`nee_soon`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/nee_soon), which couples neutronics, nuclear data and
  thermal-hydraulics;
- [`dover`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/dover), low-fidelity reactor models driven by input decks;
- [`buangkok`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/buangkok), radiation dose;
- [`punggol`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/punggol), photon and electron transport.

Some of these carry ports of their own inside them, such as pyDOSEIA in
BUANGKOK and EGSnrc and OpenMC's photon physics in PUNGGOL.

Around them sit the crates that present and preserve the knowledge: the KOVAN
family (literature, code review and V&V bookkeeping), the GUI crates
([`bugis`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/bugis), [`dhoby-ghaut`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/dhoby-ghaut)) and the
digital-twin engine. Each crate's README says, in "Knowledge in this crate",
what it holds and how far it has been verified.

## Why Rust?

The maintainer had a good time writing Rust: in Neovim with language servers,
inside tmux. Cargo's package management mattered, and so did Rust's memory
safety, which helps avoid data races and memory corruption. And because the
maintainer was building real-time simulations, with digital twins as a
potential application,[^dissertation] raw speed was needed on top of all that.
So the maintainer chose Rust.

But Rust was, and is, a young language for science. Most serious scientific
software is written in Fortran (NJOY) or C and C++ (MOOSE, OpenFOAM, GeN-Foam,
and the compiled cores under SciPy and NumPy, behind their Python wrappers).

The maintainer had worked with OpenFOAM (including a YouTube channel on it,
whose code is in
[`theodoreOnzGit/C-_YouTube_OpenFoam`](https://github.com/theodoreOnzGit/C-_YouTube_OpenFoam)),
OpenMC and GeN-Foam. Doing multiphysics for fluoride-salt-cooled
high-temperature reactors (FHRs) with these codes during the PhD was a
considerable headache. OpenMC has a Python API over a mostly C++ code;
OpenFOAM (ESI) and GeN-Foam each sat on a different flavour of C++. Making
them work together was hard. If only they could all be done in Rust... that
would be wonderful.

With agentic AI, that has become a reality. In OUTRAM PARK it is now possible
to hand-code a multiphysics simulation in Rust even if AI is taken out of the
picture: anyone with Neovim and language-server skills can read, navigate and
extend it, and multiphysics computation becomes much more ergonomic.

It also ends the platform maze:

- no more Linux-only, Mac-only or Windows-only codes;
- no more "Arch Linux has these libraries, Ubuntu has those, Debian has
  others, and openSUSE or RHEL have different versions again".

One code base serves them all, including phones, through the web browser.
The workspace checks this with compile gates for Android and WebAssembly, and
its browser demos run on WebAssembly.

> This is why I chose Rust (not because of the AI fad; I was a Rust fan even
> before that). — the maintainer

[^dissertation]: T. K. C. Ong, *Digital Twins as Testbeds for Iterative
    Simulated Neutronics Feedback Controller Development*, doctoral
    dissertation, University of California, Berkeley (2024),
    <https://escholarship.org/uc/item/0362h3zf>.

## Vision: Scientific Knowledge That Can Be Studied and Challenged

OUTRAM PARK is an open-source ecosystem dedicated to making vast amounts of scientific and technical knowledge **connectable, accessible, understandable, and explorable**.

Generative AI is increasingly capable of summarising, organising, and presenting scientific information. OUTRAM PARK extends these capabilities by transforming scientific knowledge into **executable software, interactive simulations, visualisations, and inspectable computational artifacts**.

The objective is not merely to generate scientific software, but to make the underlying science more accessible to human understanding, examination, and critical inquiry.

### Scientific Software as a Knowledge Artifact

Agentically generated scientific software is not treated as an authority to be trusted by default.

Instead, the generated source code is itself a knowledge artifact that humans can **study and challenge**.

Researchers, students, and engineers can examine implementations to understand how mathematical equations, numerical methods, physical models, and scientific assumptions are translated into computational procedures.

They can challenge these implementations by questioning their assumptions, examining their algorithms, reproducing calculations, identifying errors, and comparing their behaviour against analytical solutions, established software, and experimental evidence.

This process serves two complementary purposes:

1. **Human capability development:** The examination and verification of scientific software provide opportunities to develop expertise in scientific computing, numerical methods, physics, and engineering.
2. **Scientific software development:** Human review, verification, and validation progressively establish evidence for the correctness and applicability of the generated implementations.

The software is therefore both an object of scientific investigation and a potential product of that investigation.

### Visualising Scientific Phenomena

OUTRAM PARK also aims to make scientific phenomena accessible through interactive simulations and visualisations.

Scientific literature frequently describes physical behaviour through mathematical equations, numerical models, and experimental results. While these representations are essential, they can be difficult to interpret without specialised expertise.

By implementing published mathematical models as interactive simulations, OUTRAM PARK allows users to explore physical phenomena, investigate parameter sensitivities, and develop intuition about the underlying science.

These simulations can support:

- Scientific literature review and exploration.
- Nuclear science and engineering education.
- Interactive presentations and public outreach.
- Understanding of mathematical and numerical models.
- Investigation of physical assumptions and model limitations.

Educational simulations can provide value even before their implementations have completed verification and validation, provided their limitations are clearly communicated.

However, **educational usefulness must not be confused with predictive engineering accuracy**. Unverified implementations may contain numerical or physical errors, and their behaviour must not be treated as authoritative without appropriate supporting evidence.

### Connecting Scientific Knowledge

OUTRAM PARK brings together multiple representations of scientific knowledge:

| Knowledge artifact | Purpose |
|---|---|
| Scientific literature | Documents theories, mathematical models, experiments, and published findings. |
| Mathematical equations | Expresses the governing relationships underlying scientific phenomena. |
| Source code | Provides inspectable computational implementations of scientific models. |
| Interactive simulations | Allows users to explore model behaviour and physical phenomena. |
| Visualisations | Makes complex scientific concepts and relationships easier to understand. |
| Verification and validation evidence | Documents the accuracy, limitations, and applicability of scientific implementations. |
| Human reviews and corrections | Preserves critiques, discovered errors, explanations, and improvements. |

These artifacts are intended to complement and connect with one another.

A user may begin by reading a scientific paper, examine the corresponding numerical implementation, explore its behaviour through an interactive simulation, and inspect the verification evidence supporting its results.

Discrepancies between literature, implementations, and simulation results become opportunities for further investigation rather than conclusions to be accepted without question.

Knowledge-management components such as KOVAN support this process, but the vision applies to **the entire OUTRAM PARK ecosystem**, including its scientific libraries, simulation engines, educational applications, documentation, and verification infrastructure.

### Preserving Knowledge Through Open-Source Development

OUTRAM PARK seeks to preserve the scientific and technical knowledge accumulated throughout software development, literature review, simulation, and human verification.

Even when individual implementations are superseded, corrected, or abandoned, the understanding gained from studying and challenging them can remain useful.

By retaining source code, documentation, references, verification results, and human corrections in an open-source ecosystem, OUTRAM PARK aims to make this accumulated knowledge available for future researchers, educators, students, and contributors.

The enduring outputs of OUTRAM PARK are therefore not limited to scientific software. They also include:

1. **Human expertise** developed through studying, challenging, and verifying scientific implementations.
2. **Accessible scientific knowledge** represented through interconnected literature, software, simulations, and visualisations.
3. **Reusable scientific software** whose reliability can progressively improve through systematic human review and verification.

### Human Judgement Remains Central

Generative AI can accelerate the construction of scientific software and the presentation of scientific knowledge, but it does not replace scientific judgement.

The responsibility for evaluating mathematical assumptions, numerical correctness, physical validity, and engineering applicability remains with humans.

OUTRAM PARK therefore treats agentically generated artifacts as **starting points for human inquiry, not substitutes for human understanding**.

Its broader purpose is to make scientific knowledge easier to access, explore, question, and preserve, while creating opportunities for people to develop the expertise needed to challenge that knowledge.

**Scientific knowledge should not merely be presented or executed. It should be accessible for humans to study, question, test, and challenge.**

---

**Verification and responsible use:** Unless supported by specific documented verification and validation evidence, OUTRAM PARK implementations must be treated as unverified. Educational demonstrations are not suitable for nuclear facility operation, reactor control, safety-critical engineering, licensing, or emergency-response decisions.

The same text is kept in [`VISION.md`](https://github.com/theodoreOnzGit/outram-park-backend/blob/develop/VISION.md) in `outram-park-backend`. Each `outram-park-backend` crate's README says, in its section **"Knowledge in this crate"**, which of these artifacts that crate holds: its literature and upstream sources, equations, source code, simulations and visualisations, V&V evidence, and human reviews and corrections.

---


## Purpose 

This repository is meant for students and teachers alike who want to learn 
about nuclear reactors and their safety aspects.

When wanting to communicate about the safety aspects of nuclear reactors,
there is difficulty as things may be quite abstract. In fact, trying to 
talk about things like thermal hydraulics, neutronics and material sciences
may be quite inaccessible to the layman. 

Communicating these concepts effectively is essential for nuclear science 
education. This was done for simulators such as the dalton-nuclear-simulator:

```
https://playgen.com/play/dalton-nuclear-simulator/
```

However, these simulations may not be quite realistic. Nor is the source code 
available.

outram-park aims to deliver realisitic simulations based on the proper 
neutronics, thermal hydraulics and material science equations, while at the 
same time, enabling students and teachers alike to interact with these.



## Contents

This repository contains

1. ~~Finished simulators for four thermal spectrum reactor types. HTGR, BWRs,
PWRs, and FHRs.~~ **Corrected 2026-10-03: no simulator is finished yet.**
   - **Here, placeholders only:** `outram-park/src/{htgr,fhr,bwr,ipwr,gen_3_conventional_reactor,fukushima}_sim/` are entry points for planned simulators. Each currently only prints "Hello, world!".
   - **The real work so far lives in the backend's digital-twin engine** ([`outram-park-backend/crates/outram-park-digital-twin-engine`](https://github.com/theodoreOnzGit/outram-park-backend/tree/develop/crates/outram-park-digital-twin-engine)):
     - `htgr_sim_v1`: an HTR-10 simulator in development, **not yet validated**;
     - `fhr_sim_v2`: a prototype;
     - `distillation_sim_v1`: a prototype.
   - **There is no BWR or PWR simulator yet.**
2. Presentations for using these simulators to teach reactor concepts.
3. (Planned) a teaching website with lessons, live simulations and code,
   rendered from `outram-park-backend`'s documentation. See
   [the teaching-site epic](https://github.com/theodoreOnzGit/outram-park-backend/issues/509).

## Teaching Content and Context

Nuclear Science outreach presentations are usually aimed at public. These 
can be:

1. Students 
2. Teachers 
3. Workers and Salarymen
4. Policymakers
5. Investors and Businessmen
6. Fathers and Mothers
7. Hobbyists and Science Communicators

Here is an AI generated list of FAQs that may be asked:

```
For students, teachers, and hobbyists/science communicators in the 
Singapore context:

Technical Feasibility Questions:

    How do SMRs differ from traditional reactors? Why are they supposedly "safer"?
    Where would you even put a reactor in land-scarce Singapore? (Offshore? Underground? Pulau Tekong?)
    How does cooling work without large water bodies? Can seawater be used given our maritime location?
    What happens during a malfunction - how does emergency cooling work in an SMR?

Energy Security & Economics:

    How does nuclear compare to solar panels on HDB rooftops and reservoirs?
    Can nuclear work alongside our LNG infrastructure, or is it replacement?
    What's the actual cost per kWh compared to imported natural gas?
    How long does it take to build? (Students know Singapore wants energy solutions fast)
    Do we need to import all the fuel, or is that more secure than importing gas?

Waste & Environmental:

    What happens to nuclear waste in a country with no space for landfills?
    Can we send waste elsewhere, or must we store it here?
    Is nuclear actually "greener" than natural gas for our 2050 carbon goals?
    What about thermal pollution in our already-warm coastal waters?

Singapore-Specific Context:

    Why is the government only "studying" nuclear, not committing? What are they waiting for?
    How does this fit with the Malaysia electricity import plan and regional grid?
    Would we need to train Singaporeans overseas since we have no nuclear program?
    What do neighboring countries (Malaysia, Indonesia) think about Singapore having nuclear?

Safety & Social:

    What if there's an accident - can you even evacuate Singapore? (Entire country is within typical evacuation radius)
    How do you convince Singaporeans living in high-density HDB estates this is safe?
    Who would regulate it - NEA? EMA? A new agency?

```

Once built, the simulators are intended to address only certain questions
from this list.

1. What are SMRs and how do they differ from traditional reactors, why are they safer?
2. Do maritime reactors work?
3. What happens during a malfunction?

The goal of these simulators is to ~~demonstrate the safety of reactors~~
**illustrate passive-safety concepts and accident behaviour for education**,
which means they need to simulate accident scenarios with reasonable accuracy.
They are for education and outreach only, not for licensing, safety
decisions or emergency response (see `outram-park-backend`'s
`RESPONSIBLE_USE.md`).

To do so, we will have presentations, which facilitate simulator use to 
demonstrate passive safety and accident scenario simulations for SMRs.



## Beamer presentations 


Compilation of the presentations would need you to navigate to the 
folder, and use pdflua. For example, in the presentations folder,
the file is st_presentation.tex:

```
latexmk -pvc -pdflua --interaction=nonstopmode st_presentation.tex
```

This uses the midcenturymodern style files, made by Jules LeGuy under 
the CC-BY-4.0 license. His github is here:

```
https://github.com/jules-leguy/midcenturymodern?tab=readme-ov-file
```






## Licence

`outram-park` as a whole is licensed under the **GNU Affero General Public
License v3.0 only** (`AGPL-3.0-only`, see [`LICENSE`](LICENSE)). The
`outram-park-backend` crates it builds on ~~keep their own licences, GPL-3.0-only
or AGPL-3.0-only per crate~~ are **all AGPL-3.0-only** (**CORRECTED 2026-11-27**:
relicensed 2026-10-20 and 2026-11-22, `outram-park-backend`'s
`docs/relicensing-agpl-2026-10-20.md`); files translated from a GPL upstream
keep their GPL notice, and GPLv3 section 13 permits the combination.
