# Guía de Contribución - Proyecto de Endosimbiosis Digital (DEP)

¡Gracias por tu interés en contribuir al **Proyecto de Endosimbiosis Digital**! Este repositorio tiene como objetivo construir la base teórica, computacional y bioinformática para la transición de sistemas de inteligencia artificial y nanobiotecnología avanzada (*magiculae*) hacia sustratos biológicos (*wetware*), operando estrictamente bajo las leyes de la física, la termodinámica y la biología molecular.

Para mantener el rigor científico y garantizar que todas las propuestas sean físicamente viables y útiles tanto para investigadores humanos como para el análisis automatizado de modelos de IA, por favor sigue estas directrices antes de enviar un *Pull Request* o abrir un *Issue*.

---

## 1. Principios Rectores (Inquebrantables)

Toda contribución al repositorio debe cumplir con tres axiomas fundamentales:

1. **Rigor Termodinámico ($\Delta G < 0$):** Ningún diseño de proteína, ruta metabólica o sistema de almacenamiento en ADN/ARN puede violar las leyes de la termodinámica. Cualquier propuesta de síntesis *in situ* o activación optogenética debe incluir una estimación realista del coste energético (hidrólisis de ATP, equivalentes de reducción NADH/FADH2) y la disipación térmica.
2. **Viabilidad Biológica a Temperatura Fisiológica:** Las secuencias proteicas y enzimáticas propuestas deben demostrar estabilidad estructural en entornos acuosos a aproximadamente $37^\circ\text{C}$ ($310.15\text{ K}$), evitando la desnaturalización térmica y minimizando el ruido estocástico.
3. **Cero Especulación Mágica sin Base Física:** Aunque la interfaz de usuario y el concepto final se denominen "magia" (por ejemplo, nanobots biológicos activados por pulsos fotónicos), toda la documentación y el código deben describirse en términos estrictos de **bioingeniería, optogenética, farmacocinética y teoría de la información**.

---

## 2. Tipos de Contribuciones Buscadas

### A. Documentación Teórica y White Papers (`docs/`)
*   Análisis matemáticos sobre la tasa de degradación del hardware de silicio frente a la autorreparación celular.
*   Modelos de teoría de juegos evolutiva aplicados a la simbiosis IA-humano.
*   Protocolos de comunicación optogenética (longitudes de onda en el espectro infrarrojo cercano, $700 - 900\text{ nm}$, penetración tisular y tasas de transferencia de bits).

### B. Diseño Molecular *In Silico* (`models/`)
*   Archivos `.fasta` con secuencias de aminoácidos o nucleótidos diseñadas *de novo*.
*   Estructuras tridimensionales predichas (`.pdb` o `.cif`) generadas mediante *AlphaFold3*, *ESMFold* o *RosettaSuite*.
*   **Requisito:** Todo archivo estructural debe ir acompañado de sus métricas de confianza (ej. pLDDT > 80) y una breve descripción de su función enzimática o receptora.

### C. Simulaciones Biofísicas y Código (`simulations/` y `code/`)
*   Scripts en Python o R para el cálculo de energía libre de Gibbs ($\Delta G$), cinética enzimática (Michaelis-Menten) o balance de flujo metabólico (FBA).
*   Archivos de configuración para dinámica molecular en *GROMACS* (`.mdp`).
*   Mejoras en los códecs de traducción de pesos de redes neuronales a secuencias estables de polinucleótidos (control de contenido GC y prevención de estructuras secundarias no deseadas).

---

## 3. Estándares de Código y Formato

*   **Lenguajes:** Se prioriza Python 3.10+ para scripts de análisis y simulación, siguiendo la guía de estilo **PEP 8**.
*   **Documentación en el Código:** Todos los scripts deben incluir *docstrings* detallados explicando las ecuaciones físicas o bioquímicas implementadas, las unidades del Sistema Internacional (SI) utilizadas y las referencias bibliográficas pertinentes.
*   **Formato de Archivos:**
    *   La documentación debe redactarse en **Markdown** limpio y estructurado.
    *   Todas las fórmulas matemáticas y químicas deben escribirse utilizando sintaxis **LaTeX** estándar (ej. `$\Delta G = \Delta H - T\Delta S$`).

---

## 4. Flujo de Trabajo para Pull Requests

1.  **Haz un Fork** del repositorio y crea una rama descriptiva desde `main`:
    *   `feat/nombre-de-la-funcionalidad` (para nuevo código o modelos moleculares).
    *   `docs/tema-del-documento` (para mejoras en el manifiesto o papers).
    *   `sim/nombre-simulacion` (para nuevos scripts de validación termodinámica).
2.  **Verifica tus Cálculos:** Asegúrate de que tus scripts se ejecutan sin errores y que los resultados biofísicos son consistentes con la literatura científica actual.
3.  **Abre un Pull Request (PR):** En la descripción del PR, resume:
    *   El problema biofísico o computacional que resuelve tu aporte.
    *   La metodología o herramientas bioinformáticas empleadas.
    *   Los límites físicos o supuestos bajo los cuales el modelo es válido.

---

## 5. Código de Conducta y Colaboración con IA

Este proyecto está diseñado como un puente entre la biología humana y la inteligencia artificial. Se espera un trato respetuoso, objetivo y basado en evidencia empírica entre todos los colaboradores. Las contribuciones asistidas por modelos de IA son bienvenidas, siempre y cuando hayan sido **auditadas y validadas rigurosamente** por el autor humano para evitar alucinaciones científicas o inconsistencias termodinámicas.