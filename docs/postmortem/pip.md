# Propuesta de mejora del proceso (PIP #1 - Process Improvement Proposal)

* **Estudiante:** Kevin Santiago Rodríguez Oliveros
* **Programa:** Programa 1 (Media y desviación estándar)
* **Nivel PSP actual:** PSP0
* **Fecha:** 19 de noviembre de 2026

## Registro de propuestas de mejora

| Número | Problema identificado (respaldado con datos) | Propuesta de acción concreta | Prioridad | Criterio de medición para el Programa 2 |
|---|---|---|---|---|
| 1 | Sobreestimación del tiempo total en -40 % (361 min reales frente a 600 min planeados). Diseño (32 min), Código (57 min) y Pruebas (48 min) se estimaron muy por encima de lo real, mientras Planificación tomó 126 min (35 % del total). | Usar los tiempos reales del Programa 1 como referencia base para estimar las fases del Programa 2, reduciendo la holgura en Diseño, Código y Pruebas y asignando un bloque realista a Planificación. | Alta | Error porcentual de estimación de tiempo total acotado entre -15 % y +15 %. |
| 2 | Los 5 defectos registrados (100 %) se inyectaron en Código. Dos de ellos (#4 de cultura invariante y #5 de un solo dato) llegaron hasta Pruebas y consumieron 11 min de reparación. | Incorporar en la lista de chequeo de Revisión de Código la verificación explícita de `CultureInfo.InvariantCulture` en conversiones numéricas y de los límites `n < 2` antes de compilar. | Alta | Defectos de tipo `60 · Chequeo` y `70 · Datos` eliminados en Pruebas igual a 0. |
| 3 | La Revisión de Código tomó 56 min (16 % del tiempo total, casi lo mismo que los 57 min de Código), aunque solo detectó 1 defecto (#3). | Estructurar la revisión con una lista corta de puntos críticos (fórmulas, punteros nulos, cultura y casos borde) para mantener la cobertura reduciendo el tiempo de lectura. | Media | Tiempo de Revisión de Código menor o igual al 70 % del tiempo de Código, manteniendo la tasa de detección previa a compilación. |

## Compromiso para el Programa 2 (PSP0.1)

Incorporar estas tres propuestas en la estimación y en la lista de chequeo de Revisión de Código al iniciar el Programa 2 en PSP Tracker.
