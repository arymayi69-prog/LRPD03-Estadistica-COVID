# LRPD03 – Estadística COVID

**Universidad Privada San Juan Bautista**  
**Facultad de Ciencias de la Salud**  
**Escuela Profesional de Tecnología Médica**  
**Especialidad de Laboratorio Clínico y Anatomía Patológica**

## Información del proyecto

- **Título:** Factores asociados a la mortalidad hospitalaria en pacientes con COVID-19 y diabetes mellitus mediante modelos de regresión logística.
- **Asignatura:** Sistematización y Métodos Estadísticos
- **Docente:** Mag. Elmer Leonidas Landeo Alfaro
- **Estudiante:** Ramos Vergara Ariana Maryori
- **Ubicación:** Ica, Perú
- **Año:** 2026

## Descripción

Este proyecto documenta un flujo de trabajo de análisis estadístico reproducible, con organización de archivos y control de versiones. El análisis descrito en el informe utiliza una cohorte de 287 pacientes con diagnóstico de COVID-19 y diabetes mellitus, a partir del conjunto de datos `s12_hipert_covid.csv`.

El procesamiento y la documentación del análisis se plantearon con R, RStudio y Quarto. Git y GitHub se emplean para el seguimiento de cambios y la publicación del proyecto.

## Estructura prevista del repositorio

```text
LRPD03-Estadistica-COVID/
├── datos/
│   └── s12_hipert_covid.csv
├── scripts/
│   └── reporte_lrpd03.qmd
├── resultados/
│   └── reporte_lrpd03.html
├── README.md
└── lrpd_semana_15_sistematizacion.Rproj
```

> La estructura anterior describe los archivos mencionados en el informe. Para que el proyecto sea reproducible, se deben incorporar al repositorio los archivos originales correspondientes; este README por sí solo no contiene la base de datos, el código Quarto ni el reporte HTML.

## Herramientas y paquetes

- R y RStudio
- Quarto
- Git y GitHub
- `tidyverse`
- `here`
- `rio`
- `gtsummary`
- `car`
- `performance`
- `broom`
- `cardx`
- `broom.helpers`

## Procedimiento general

1. Organizar la base de datos en `datos/`.
2. Mantener el código fuente Quarto en `scripts/reporte_lrpd03.qmd`.
3. Renderizar el documento Quarto para generar el informe HTML en `resultados/`.
4. Utilizar Git para registrar los cambios y GitHub para alojar el repositorio.

## Síntesis de resultados reportados

El informe señala que el modelo de regresión logística multivariada fue seleccionado con un AIC de 313.46 y que no se identificó multicolinealidad según la evaluación del VIF.

| Variable | OR ajustado (IC 95 %) | Valor p | Interpretación reportada |
|---|---:|---:|---|
| Edad (años) | 1.06 (1.04–1.09) | < 0.001 | Por cada año adicional, los odds de mortalidad hospitalaria aumentaron 6 %. |
| Frecuencia cardiaca (lpm) | 1.03 (1.01–1.05) | < 0.001 | Por cada latido por minuto adicional, los odds de mortalidad aumentaron 3 %. |
| Hipertensión arterial | No informado | > 0.05 | No mostró asociación estadísticamente significativa tras el ajuste. |
| Frecuencia respiratoria (rpm) | No informado | > 0.05 | Fue significativa en el análisis crudo, pero perdió significancia en el modelo multivariado final. |

Estos valores se reproducen tal como aparecen en el informe entregado y deben interpretarse dentro de las limitaciones de la base de datos y del modelo utilizado.

## Conclusiones reportadas

- Se describe la implementación de un repositorio público con una estructura organizada en carpetas `datos`, `scripts` y `resultados`.
- RStudio y Quarto se utilizaron para automatizar el análisis y generar un informe HTML.
- En la cohorte analizada, la edad y la frecuencia cardiaca al ingreso se identificaron como predictores independientes asociados a la mortalidad hospitalaria.

## Repositorio

https://github.com/arymay69-prog/LRPD03-Estadistica-COVID

---

**Nota:** Este archivo README resume la información del informe académico LRPD 03. La disponibilidad pública del repositorio no implica que los archivos de datos, scripts o resultados ya estén cargados; deben añadirse por separado.
