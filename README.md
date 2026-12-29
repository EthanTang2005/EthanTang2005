# Yichen Tang

<a href="https://ethantang2005.github.io/#ligand"><img align="right" width="23%" src="assets/l21.png" alt="Compare ligand L21 with its mirror image on my website"></a>

I’m a chemistry undergraduate in the **Cuiying Honors Program at Lanzhou University**. I study selectivity in nickel-catalyzed reactions and build [AI agents](https://ethantang2005.github.io/#agents) for computational chemistry.

[Research website](https://ethantang2005.github.io/) · [yctang2005@gmail.com](mailto:yctang2005@gmail.com)

## AI agent development

- **[AgentFlow](https://ethantang2005.github.io/#agentflow)** — I built a Python and SQLite tool to coordinate Codex agents on my thesis. It tracks task dependencies, saves context for handoffs and requires a separate reviewer to accept each result before dependent work starts.
- **[Research supervisor](https://ethantang2005.github.io/#supervisor)** — My research agent monitors long-running ORCA calculations. It flags outdated job reports and checks that the output still matches the version reviewed for a scientific claim.

[Try a simulated ORCA review](https://ethantang2005.github.io/#agent-example)

## Recent work · December 2026

- **[Nickel catalysis](https://ethantang2005.github.io/#nickel)** — I built a workflow to generate paired starting geometries for radical capture at nickel, then screened transition-state candidates with GFN2-xTB scans, ORCA optimizations and vibrational analysis.
- **[Chirality and machine learning](https://ethantang2005.github.io/#selectivity)** — I tested how well chirality-sensitive Uni-Mol2 features and physical descriptors predict the magnitude of enantiomeric excess for held-out ligands. I compared fixed and learned weights across reaction stages, tested multiple kernel learning and prepared a blind test on new ligands.
- **[Thin-film spectroscopy](https://ethantang2005.github.io/#spectroscopy)** — I’m helping develop automated measurements of amplified spontaneous emission in organic thin films. My work includes 3D modeling of the experimental setup.
- **[optoclaw-lite](https://ethantang2005.github.io/#literature)** — I built a literature workbench that links photovoltaic performance data to the device, preparation conditions and source paper behind each measurement.
- **[Data and writing](https://ethantang2005.github.io/#notes)** — I indexed raw ¹H and ¹³C NMR data and drafted a review on molecular recognition and confinement in supramolecular catalysis.

[Try the L21 mirror test](https://ethantang2005.github.io/#ligand) · [Reproduce it in RDKit](https://github.com/EthanTang2005/EthanTang2005.github.io/tree/main/examples)

## Selected projects

### [KINETIQ LAB](https://ethantang2005.github.io/#tennis)

I built a tennis video analysis tool that runs in the browser. It uses MediaPipe to break down a swing, tracks the ball across frames and lets players mark contacts and bounces for a narrated replay. Videos stay on the player’s device.

[Explore a forehand down the line and the crosscourt reply](https://ethantang2005.github.io/#rally)

### [NiAsymCoupling](https://github.com/EthanTang2005/NiAsymCoupling)

I curated **7,935 literature result rows**, including **4,596** in the main nickel-catalyzed C(sp²)–C(sp³) coupling set. Records link selectivity to structures, conditions and sources. A row may summarize several experiments or repeat a result reported elsewhere.

[SQLite and CSV · v2.0.0](https://github.com/EthanTang2005/NiAsymCoupling/releases/tag/v2.0.0) · [Python query](https://github.com/EthanTang2005/NiAsymCoupling/blob/v2.0.0/examples/query.py)

### [TLC Pool](https://github.com/EthanTang2005/TLC_POOL)

I built a planner for manual silica columns. It uses R<sub>f</sub> values from a scouting TLC plate to estimate elution windows, suggest fraction volumes and flag tubes to check by TLC before pooling.

[Try the planner](https://tlc-pool-lab.yctang2005558082.chatgpt.site/) · [Inspect the benchmark](https://github.com/EthanTang2005/TLC_POOL#public-data-benchmark)

## Background

In the **Toste group at UC Berkeley**, I worked on photochemical [2+2] cycloadditions and asymmetric sulfur(IV) oxidation. I also contribute to Opto-CLAW through molecular structure preparation and literature curation.

I work with Python, SQLite, RDKit, PyTorch, scikit-learn, xTB, ORCA and Gaussian.
