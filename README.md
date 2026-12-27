# Fourier Analysis

**Series, transformada y síntesis espectral**

**Estado:** Estructura inicial; no hay dossier final publicado. · `TATTO-08`

[Atlas de ingeniería visual](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

## 1. Alcance Preliminar

Demostración matemática de la expansión en Series de Fourier, ortogonalidad en L2, paso al límite hacia la Transformada de Fourier, síntesis espectral e identidad de Parseval.

## 2. Estándares Previstos

- **Motor documental:** LuaLaTeX modular (main.tex -> main.pdf) con patrón wrapper + body y embebido ISO 32000-1 (embedfile).
- **Síntesis gráfica:** TikZ + PGFPlots (descomposición armónica, fenómeno de Gibbs y dualidad tiempo-frecuencia).
- **Validación computacional:** Verificación simbólica y espectral en Python (SymPy/NumPy/FFT) y MATLAB (.m).
- **Rigor paramétrico:** Formulación 100% simbólica/agnóstica en teoría y figuras canónicas; valores concretos confinados a simulations/.

## 3. Estructura del Proyecto

```text
08_demostracion_fourier/
├── README.md          # Esta ficha del proyecto
├── GOAL.md            # Meta, criterios verificables y restricciones (pendiente de detalle)
├── PLAN.md            # Plan táctico de capítulos y Phase Gates (pendiente de detalle)
├── KnowledgeBase/     # Fuentes primarias y catálogo de referencias
├── preamble/          # Preámbulos modulares LaTeX
├── chapters/          # Capítulos del dossier
├── appendices/        # Anexos y modelos embebidos ISO 32000-1
├── figures/tikz/      # Figuras vectoriales standalone
├── simulations/       # Modelos verificables (python, matlab)
└── attachments/       # Entregables consolidados
```

## Próximo entregable

Definir la demostración de ortogonalidad, expansión y síntesis de Fourier; incorporar gráfica reproducible y validación numérica conforme al plan.

---

**Licencia:** [licencia publicada del Atlas (CERN-OHL-S-2.0)](https://github.com/alonsoalvaradohr/engineering-visual-atlas/blob/main/LICENSE). Este repositorio independiente no incorpora actualmente un archivo `LICENSE` propio; el enlace no amplía por sí mismo los permisos de reutilización.
