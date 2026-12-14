# TA-PFC-02 — Elicitación con evidencias, análisis, priorización y casos de uso

Repositorio de entrega de la asignatura **Ingeniería de Requerimientos (ISR-401)**,
UTEQ, SPA 2026–2027. Proyecto Fin de Curso: **Sistema de Gestión para Restaurante
con Módulo de Inteligencia Artificial (SGR-IA)**, organización cliente
**El Balcón Restaurant** (Quevedo, Los Ríos).

**URL del repositorio:** https://github.com/jean200525/pureba

**Integrantes**

- Robinson Espinoza Jeanpierre (líder; correcciones de la E1, requisitos y análisis)
- Naranjo Alfonzo Anthony Alexander (elicitación y modelado)
- Sánchez Centeno Roselyn Andreina (calidad documental y trazabilidad)

**Docente:** Gleiston Cicerón Guerrero Ulloa, PhD.

**Cierre:** sábado 26 de diciembre de 2026, 23:59.

## Estructura

```
.
├── TA-PFC-02/
│   ├── main.tex                 Documento principal
│   ├── main.pdf                 PDF generado desde main.tex
│   ├── referencias.bib          Bibliografía en formato BibLaTeX (estilo IEEE)
│   ├── secciones/               Secciones del documento
│   └── figuras/                 Diagramas TikZ (dependencias y casos de uso)
├── evidencias/
│   ├── MANIFIESTO.md            Registro de evidencias privadas (nombres, fechas, SHA-256)
│   └── TRAZABILIDAD.md          Matriz evidencia → requisito
└── SGA/
    ├── TA-PFC-02_SGA.tex        PDF de una página para el SGA
    └── TA-PFC-02_SGA.pdf        Versión compilada
```

## Compilación reproducible

**Compilador:** MiKTeX o TeX Live con `pdflatex` y `biber`.

**Archivo principal:** `TA-PFC-02/main.tex`.

Desde la carpeta `TA-PFC-02/`:

```bash
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

Se usa **`biber`, no `bibtex`**: el preámbulo carga
`\usepackage[backend=biber,style=ieee]{biblatex}` y el documento cierra con
`\printbibliography`.

**Dependencias LaTeX:** `babel-spanish`, `geometry`, `array`, `tabularx`,
`longtable`, `booktabs`, `colortbl`, `xcolor`, `enumitem`, `multirow`,
`fancyhdr`, `lastpage`, `tcolorbox` (opción `most`), `csquotes`, `inputenc`,
`fontenc`, `tikz` (librerías `positioning`, `arrows.meta`, `calc`,
`shapes.geometric`), `hyperref`, `biblatex` con estilo IEEE y el ejecutable
`biber`.

El PDF del SGA se compila aparte, desde la carpeta `SGA/`:

```bash
pdflatex -interaction=nonstopmode TA-PFC-02_SGA.tex
```

## Evidencias

La evidencia de campo son las entrevistas `ENTR-01`, `ENTR-02` y `ENTR-04`
(ejecutadas en noviembre de 2026), con transcripción, video, audio y
consentimiento firmado. `ENTR-03` está descartada: su transcripción es anterior
a la grabación y se deja para repetir. Los originales —audios, videos,
transcripciones, fotografías de consentimientos y carta de aceptación— quedan en
la carpeta institucional privada; el repositorio público solo publica nombres de
archivo, fechas, duraciones y huellas SHA-256 en `evidencias/MANIFIESTO.md`.

No se publican nombres, cédulas, teléfonos, correos, firmas ni grabaciones. Las
citas del informe son paráfrasis anónimas.

## Alcance de esta entrega

Esta entrega trabaja solo sobre el repositorio `pureba`. El repositorio de la
entrega 1 (`https://github.com/Roselyn15/ISR401-NRS`) se usa como referencia y no
se modifica.
