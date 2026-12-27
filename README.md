<div align="center">

# Fourier Analysis
### Series, transformada y síntesis espectral

[![Objetivo](https://img.shields.io/badge/Documentacion-objetivo-005596?style=for-the-badge)](GOAL.md)
[![Plan](https://img.shields.io/badge/Ruta-desarrollo-479A5F?style=for-the-badge)](PLAN.md)
[![Estado](https://img.shields.io/badge/Estado-Estructura_inicial-64748B?style=for-the-badge)](PLAN.md)

[Atlas de ingeniería](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

</div>

---

## Estado de partida

Este proyecto conserva su estructura inicial y sus documentos de objetivo y planificación. No existe todavía un dossier final ni un esquema validado publicado; la portada no simula una lámina terminada.

---

## Ruta de desarrollo prevista

Secuencia propuesta para preparar los entregables técnicos; no representa un desarrollo terminado.

~~~mermaid
flowchart LR
    A["Base ortogonal"] --> B
    B["Coeficientes y expansión"] --> C
    C["Síntesis y dualidad tiempo-frecuencia"] --> D
    D["Verificar Parseval y gráfica"]
    classDef a fill:#1e293b,stroke:#3b82f6,color:#f8fafc
    classDef b fill:#0f172a,stroke:#10b981,color:#f8fafc
    class A,B a
    class C,D b
~~~

---

## 1. Alcance Preliminar

Demostración matemática de la expansión en Series de Fourier, ortogonalidad en L2, paso al límite hacia la Transformada de Fourier, síntesis espectral e identidad de Parseval.

## 2. Estándares Previstos

- **Motor documental:** LuaLaTeX modular (main.tex -> main.pdf) con patrón wrapper + body y embebido ISO 32000-1 (embedfile).
- **Síntesis gráfica:** TikZ + PGFPlots (descomposición armónica, fenómeno de Gibbs y dualidad tiempo-frecuencia).
- **Validación computacional:** Verificación simbólica y espectral en Python (SymPy/NumPy/FFT) y MATLAB (.m).
- **Rigor paramétrico:** Formulación 100% simbólica/agnóstica en teoría y figuras canónicas; valores concretos confinados a simulations/.

## 3. Estructura del Proyecto

```text
fourier-analysis/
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


## Criterios mínimos de entrega

- [ ] Convenciones de series, transformada y normalización.
- [ ] Demostración de ortogonalidad y expansión.
- [ ] Dossier y figura espectral reproducibles.
- [ ] Verificación numérica de síntesis y Parseval.

Los criterios son pendientes de trabajo, no certifican avances técnicos.

---

## Contribuciones y comunidad

[Guía de contribución](CONTRIBUTING.md) · [Código de conducta](CODE_OF_CONDUCT.md) · [Citación del repositorio](CITATION.cff)

Las sugerencias y revisiones documentadas son bienvenidas mediante issues y pull requests. No se considera aceptado un cambio hasta satisfacer los criterios del proyecto.


**Referencias técnicas:** [objetivo](GOAL.md) y [plan](PLAN.md). Los estándares y métodos previstos deben verificarse antes de declarar cumplimiento.


## Licencia y citación

[Licencia CERN-OHL-S-2.0 del proyecto de referencia original](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/v1.0.0/LICENSE). Este repositorio independiente no incorpora actualmente un archivo LICENSE propio; el enlace no amplía por sí mismo los permisos de reutilización.

<div align="center">
<sub>Alonso Alvarado Hernández · Ingeniería, documentación y reproducibilidad.</sub>
</div>
