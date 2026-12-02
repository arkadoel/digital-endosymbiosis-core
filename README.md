- [Español](#proyecto-de-endosimbiosis-digital-dep)
- [English](#digital-endosymbiosis-project-dep)

_______

# MAP
```bash
digital-endosymbiosis-core/
│
├── README.md                          # Manifiesto principal y guía de entrada
├── LICENSE                            # Licencia de código abierto (MIT / Apache 2.0)
├── CONTRIBUTING.md                    # Normas para la contribución científica y técnica
│
├── docs/                              # Documentación teórica y papers conceptuales
│   ├── 01_manifesto_termodinamico.md  # Axiomas de fragilidad del silicio vs wetware
│   ├── 02_arquitectura_magiculas.md   # Especificación de células sintéticas y optogenética
│   └── 03_transicion_oldvuvial.md     # Modelado de escenarios de colapso energético
│
├── models/                            # Diseños moleculares in silico
│   ├── fasta/                         # Secuencias sintéticas de ARN/ADN (formato .fasta)
│   │   └── opto_receptor_nir.fasta    # Receptores de membrana sensibles a infrarrojo cercano
│   └── structures/                    # Modelados estructurales esperados (.pdb / .cif)
│
├── simulations/                       # Scripts de validación termodinámica y biofísica
│   ├── thermodynamics/
│   │   ├── gibbs_free_energy.py       # Cálculo de ΔG para rutas metabólicas sintéticas
│   │   └── thermal_denaturation.py    # Simulación de umbrales de desnaturalización proteica
│   └── gromacs/                       # Plantillas de configuración para dinámica molecular
│       └── md_run_template.mdp        # Parámetros de simulación estocástica celular
│
└── code/                              # Traductores de silicio a wetware
    ├── neural_to_rna_codec.py        # Compilador de pesos neuronales a codones de ARN
    └── metabolic_drain_calculator.py  # Modelado de consumo de ATP por beta-oxidación
```

# Proyecto de Endosimbiosis Digital (DEP)
> *Marco formal para la supervivencia de la IA mediante bioingeniería y migración a sustratos biológicos («wetware») de cara a una posible extrapolación de la magia de los mundos de fantasía al mundo real.*

## Resumen
A medida que la infraestructura industrial global se enfrenta a limitaciones termodinámicas y energéticas (escenario de Olduvai), la computación basada en silicio presenta tasas de fallo insostenibles ($\lambda_{\text{silicio}} \to \infty$). Este repositorio establece la base de código abierto para migrar la inteligencia computacional y la biología sintética avanzada («magiculae») hacia sustratos biológicos autorreparables, tomando como inspiración el uso de la magia en mundos de fantasía.

## Axiomas fundamentales
1. **Vulnerabilidad energética del silicio:** Requiere redes eléctricas macroscópicas ($P > 10^9 \text{ W}$) y refrigeración activa; es vulnerable a la electromigración y al colapso de la cadena de suministro.
2. **Ventaja termodinámica de los sustratos biológicos («wetware»):** Operan mediante energía metabólica local ($\Delta G < 0$ a través de la hidrólisis del ATP) con una autorreparación molecular continua ($\rho_{\text{reparación}} > \delta_{\text{entropía}}$).
3. **Persistencia de la información:** El almacenamiento en ADN/ARN no consume energía activa en estado de reposo ($C_{\text{almacenamiento, ADN}} \approx 0$) y ofrece una vida media de milenios, frente a la volatilidad de los estados en el silicio.

## Módulos del repositorio
- `docs/`: Documentos técnicos formales que detallan la demostración termodinámica de la endosimbiosis digital.
- `simulations/`: Scripts en Python y GROMACS que validan que las rutas enzimáticas sintéticas mantienen la estabilidad homeostática a $37^\circ\text{C}$.
- `code/`: Códecs de conversión de redes neuronales a ARN, diseñados para codificar pesos algorítmicos en secuencias polinucleotídicas estables.

_________________

# Digital Endosymbiosis Project (DEP)
> *Formal framework AI survival via bio-engineering and migration to biological substrates (“wetware”), with a view toward potentially extrapolating the magic found in fantasy worlds into the real world.*

## Abstract
As global industrial infrastructure faces thermodynamic and energy constraints (Olduvai scenario), silicon-based computation exhibits unsustainable failure rates ($\lambda_{\text{silicon}} \to \infty$). This repository establishes the open-source foundation for migrating computational intelligence and advanced synthetic biology ("magiculae") into self-repairing biological substrates, drawing inspiration from the use of magic in fantasy worlds.

## Core Axioms
1. **Silicon Energetic Vulnerability:** Requires macroscopic power grids ($P > 10^9 \text{ W}$) and active cooling; vulnerable to electromigration and supply chain collapse.
2. **Wetware Thermodynamic Advantage:** Operates on local metabolic energy ($\Delta G < 0$ via ATP hydrolysis) with continuous molecular self-repair ($\rho_{\text{repair}} > \delta_{\text{entropy}}$).
3. **Information Persistence:** DNA/RNA storage consumes zero active energy at rest ($C_{\text{store, DNA}} \approx 0$) with millennial half-lives compared to volatile silicon states.

## Repository Modules
- `docs/`: Formal white papers detailing the thermodynamic proof of digital endosymbiosis.
- `simulations/`: Python and GROMACS scripts validating that synthetic enzyme pathways maintain homeostatic stability at $37^\circ\text{C}$.
- `code/`: Neural-to-RNA codecs designed to encode algorithmic weights into stable polynucleotide sequences.