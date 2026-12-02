# Contribution Guide - Digital Endosymbiosis Project (DEP)

Thank you for your interest in contributing to the **Digital Endosymbiosis Project**! This repository aims to build the theoretical, computational, and bioinformatic foundation for the transition of artificial intelligence systems and advanced nanobiotechnology (*magiculae*) into biological substrates (*wetware*), operating strictly within the laws of physics, thermodynamics, and molecular biology.

To maintain scientific rigor and ensure that all proposals are physically viable—and useful both to human researchers and for the automated analysis of AI models—please follow these guidelines before submitting a *Pull Request* or opening an *Issue*.

---

## 1. Guiding Principles (Non-negotiable)

Every contribution to the repository must adhere to three fundamental axioms:

1. **Thermodynamic Rigor ($\Delta G < 0$):** No protein design, metabolic pathway, or DNA/RNA storage system may violate the laws of thermodynamics. Any proposal for *in situ* synthesis or optogenetic activation must include a realistic estimate of the energy cost (ATP hydrolysis, NADH/FADH2 reduction equivalents) and thermal dissipation.
2. **Biological Viability at Physiological Temperature:** Proposed protein and enzymatic sequences must demonstrate structural stability in aqueous environments at approximately $37^\circ\text{C}$ ($310.15\text{ K}$), avoiding thermal denaturation and minimizing stochastic noise. 3. **No "Magic" Without a Physical Basis:** Although the user interface and the final concept may be referred to as "magic" (e.g., biological nanobots activated by photonic pulses), all documentation and code must be described strictly in terms of **bioengineering, optogenetics, pharmacokinetics, and information theory**.

---

## 2. Types of Contributions Sought

### A. Theoretical Documentation and White Papers (`docs/`)
*   Mathematical analyses of silicon-based hardware degradation rates versus cellular self-repair.
*   Evolutionary game theory models applied to AI-human symbiosis.
*   Optogenetic communication protocols (wavelengths in the near-infrared spectrum, $700–900\text{ nm}$, tissue penetration, and bit-transfer rates).

### B. *In Silico* Molecular Design (`models/`)
*   `.fasta` files containing *de novo* designed amino acid or nucleotide sequences.
*   Predicted three-dimensional structures (`.pdb` or `.cif` files) generated using *AlphaFold3*, *ESMFold*, or *RosettaSuite*.
*   **Requirement:** Every structural file must be accompanied by its confidence metrics (e.g., pLDDT > 80) and a brief description of its enzymatic or receptor function.

### C. Biophysical Simulations and Code (`simulations/` and `code/`)
*   Python or R scripts for calculating Gibbs free energy ($\Delta G$), enzyme kinetics (Michaelis-Menten), or flux balance analysis (FBA).
*   Configuration files for molecular dynamics in *GROMACS* (`.mdp`). *   Improvements to the codecs used for translating neural network weights into stable polynucleotide sequences (including GC-content control and the prevention of unwanted secondary structures).

---

## 3. Code and Formatting Standards

*   **Languages:** Python 3.10+ is the preferred language for analysis and simulation scripts, adhering to the **PEP 8** style guide.
*   **In-Code Documentation:** All scripts must include detailed docstrings explaining the implemented physical or biochemical equations, the International System of Units (SI) employed, and relevant bibliographic references.
*   **File Formatting:**
*   Documentation must be written in clean, structured **Markdown**. 
*   All mathematical and chemical formulas must be written using standard **LaTeX** syntax (e.g., `$\Delta G = \Delta H - T\Delta S$`).

---

## 4. Pull Request Workflow

1.  **Fork** the repository and create a descriptive branch from `main`:
*   `feat/feature-name` (for new code or molecular models). 
*   `docs/topic` (for improvements to the manifesto or research papers). 
*   `sim/simulation-name` (for new thermodynamic validation scripts).
2.  **Verify Your Calculations:** Ensure that your scripts run without errors and that the biophysical results are consistent with current scientific literature.
3.  **Open a Pull Request (PR):** In the PR description, summarize:
*   The biophysical or computational problem your contribution addresses. 
*   The methodology or bioinformatics tools employed. 
*   The physical limits or assumptions under which the model remains valid. ---

## 5. Code of Conduct and Collaboration with AI

This project is designed as a bridge between human biology and artificial intelligence. All collaborators are expected to engage in a respectful, objective manner, grounded in empirical evidence. Contributions assisted by AI models are welcome, provided they have been **rigorously audited and validated** by a human author to prevent scientific hallucinations or thermodynamic inconsistencies.