# GA-EXP-02 - FORM: Coevaluación de exposiciones

Aplicaciones Distribuidas (ISR-701), UTEQ, SPA 2026-2027
Evaluador: Humberto Aldair Herrera Barco

Informe de coevaluación de los equipos LMRT, CCEG, EJPZ y Zambrano-Manotoa-Piguave-Silva.

## Contenido

- `coevaluacion_exp.tex`: fuente del informe
- `coevaluacion_exp.pdf`: informe compilado
- `hojas_campo/`: foto de la hoja de campo de cada equipo (LMRT, CCEG, EJPZ, Pub-Sub)

## Compilación

Requiere una distribución LaTeX (TeX Live o MiKTeX) con los paquetes `babel` (spanish), `tabularx`, `xcolor`, `ragged2e`, `amsmath`, `xurl` y `hyperref`.

```
git clone <URL del repositorio>
cd <carpeta del repositorio>
pdflatex coevaluacion_exp.tex
pdflatex coevaluacion_exp.tex
```

Se compila dos veces con `pdflatex`. No usa bibliografía ni imágenes externas, así que no hace falta biber ni bibtex.
