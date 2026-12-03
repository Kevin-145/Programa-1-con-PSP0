# Resumen del plan de proyecto (PPS - Project Plan Summary)

* **Estudiante:** Kevin Santiago Rodríguez Oliveros
* **Programa:** Programa 1 (Media y desviación estándar)
* **Nivel:** PSP0
* **Fecha de cierre:** 19 de noviembre de 2026
* **Repositorio:** https://github.com/Kevin-145/Programa-1-con-PSP0
* **Detalle de defectos:** [registro_defectos.md](registro_defectos.md)

## 1. Registro de tiempos por fase

| Fase del proceso PSP0 | Tiempo planeado (min) | Tiempo real (min) | Porcentaje del tiempo total | Desviación respecto al plan (min) |
|---|---:|---:|---:|---:|
| Planificación | 60 | 126 | 35 % | +66 |
| Diseño | 100 | 32 | 9 % | -68 |
| Código | 150 | 57 | 16 % | -93 |
| Revisión de Código | 40 | 56 | 16 % | +16 |
| Compilación | 20 | 7 | 2 % | -13 |
| Pruebas | 120 | 48 | 13 % | -72 |
| Post-Mortem | 50 | 35 | 10 % | -15 |
| Margen de contingencia | 60 | — | — | — |
| **Total acumulado** | **600** | **361** | **100 %** | **-239** |

* **Tiempo total planeado:** 10 h 00 min (600 min).
* **Tiempo total real:** 6 h 01 min (361 min).
* **Error de estimación:** (361 - 600) / 600 = **-40 %** (sobreestimación de 239 min).
* La planificación tomó 2 h 06 min (35 % del total), más del doble de lo estimado inicialmente, mientras que diseño, codificación y pruebas tomaron menos de la mitad del tiempo previsto. Dedicar 56 min a la Revisión de Código redujo los fallos que llegaron a compilación (7 min) y pruebas (48 min).

## 2. Registro de defectos inyectados y eliminados

| Fase PSP0 | Defectos inyectados | Porcentaje inyectados | Defectos eliminados | Porcentaje eliminados |
|---|---:|---:|---:|---:|
| Planificación | 0 | 0 % | 0 | 0 % |
| Diseño | 0 | 0 % | 0 | 0 % |
| Código | 5 | 100 % | 0 | 0 % |
| Revisión de Código | 0 | 0 % | 1 | 20 % |
| Compilación | 0 | 0 % | 2 | 40 % |
| Pruebas | 0 | 0 % | 2 | 40 % |
| Post-Mortem | 0 | 0 % | 0 | 0 % |
| **Total** | **5** | **100 %** | **5** | **100 %** |

## 3. Clasificación de defectos por tipo y costo de corrección

Cada defecto registrado sigue el catálogo y formato de PSP Tracker (`Fecha detección`, `Hora`, `Tipo (Estándar PSP)`, `Fase de inyección`, `Fase de remoción`, `Reparación (min)`, `Defecto origen (Fix Ref.)`, `Descripción del defecto`, `Solución aplicada`). El detalle completo por campo se encuentra en [registro_defectos.md](registro_defectos.md).

| Tipo (Estándar PSP) | Cantidad | Defectos | Reparación (min) |
|---|---:|---|---:|
| `20 · Sintaxis` | 1 | #1 | 2 |
| `40 · Asignación` | 1 | #2 | 5 |
| `60 · Chequeo` | 1 | #5 | 5 |
| `70 · Datos` | 1 | #4 | 6 |
| `80 · Función` | 1 | #3 | 4 |
| **Total general** | **5** | | **22** |

* **Costo medio en Revisión de Código:** 4.0 min por defecto (1 defecto resuelto en 4 min sobre 56 min de fase).
* **Costo medio en Compilación:** 3.5 min por defecto (2 defectos resueltos en 7 min sobre 7 min de fase).
* **Costo medio en Pruebas:** 5.5 min por defecto (2 defectos resueltos en 11 min sobre 48 min de fase).

## 4. Medición del tamaño del software (LOC)

* **Criterio de conteo aplicado:** Líneas de código C# escritas directamente en la solución, excluyendo líneas en blanco, comentarios (`//`, `///`, `/* */`) y líneas que contienen únicamente llaves de apertura o cierre (`{`, `}`).

| Archivo fuente en `src/Programa1.Estadistica/` | Responsabilidad / Capa | Líneas de código efectivas (LOC) |
|---|---|---:|
| `Program.cs` | Punto de entrada y configuración UTF-8 | 3 |
| `Aplicacion.cs` | Orquestación general del flujo y códigos de salida | 20 |
| `Dominio/Nodo.cs` | Estructura del nodo simple | 5 |
| `Dominio/ListaEnlazada.cs` | Estructura de datos dinámica con inserción O(1) | 19 |
| `Dominio/CalculadoraEstadistica.cs` | Algoritmos de media y desviación muestral | 25 |
| `Dominio/ResultadoEstadistico.cs` | Registro inmutable de resultados | 2 |
| `Dominio/DatosInsuficientesException.cs` | Excepción de dominio para n insuficiente | 4 |
| `Infraestructura/LectorArchivoNumeros.cs` | Lectura de archivos y conversión con cultura invariante | 28 |
| `Infraestructura/DatosInvalidosException.cs` | Excepción para archivo no numérico o vacío | 5 |
| `Presentacion/ConsolaUI.cs` | Interfaz de consola y formato alineado F2 | 27 |
| **Total de código nuevo desarrollado** | **10 archivos fuente en producción** | **138** |

* **Productividad neta:** 138 LOC / 6.02 horas = **22.9 LOC/hora**.
* **Densidad de defectos:** 5 defectos / 0.138 KLOC = **36.2 defectos/KLOC**.

## 5. Lista de verificación de consistencia (Checklist PSP0)

- [x] El tiempo real acumulado (361 minutos, 6 h 01 min) coincide exactamente con los registros del Time Log en PSP Tracker.
- [x] Cada defecto registrado en `registro_defectos.md` incluye fecha detección, hora, tipo estándar PSP, fase de inyección, fase de remoción, reparación (min), defecto origen (Fix Ref.), descripción y solución aplicada.
- [x] Ningún defecto tiene fase de remoción anterior a su fase de inyección, y la suma de reparación por fase no supera el tiempo total de esa fase (4 min en Revisión de Código, 7 min en Compilación y 11 min en Pruebas).
- [x] Los defectos #1 y #2 eliminados en Compilación suman exactamente los 7 minutos registrados en esa fase.
- [x] El historial de Git cuenta con confirmaciones individuales para cada fase del ciclo de vida PSP0.
- [x] Los resultados de cálculo del sistema coinciden exactamente con la Tabla 2 y Tabla 3 del Assignment Kit (550.60 / 572.03, 60.32 / 62.26 y 638.90 / 625.63).

## 6. Lecciones aprendidas

1. La sobreestimación global (-40 %) se debió a que el diseño (32 min), la codificación (57 min) y las pruebas (48 min) tomaron mucho menos tiempo del planeado (100, 150 y 120 min), mientras que la planificación consumió 126 min por el montaje inicial del entorno y la documentación del kit.
2. Invertir 56 min en Revisión de Código permitió detectar el error de fórmula muestral (#3, `80 · Función`) antes de compilar y dejó la compilación en 7 min con solo dos fallos menores (#1 y #2).
3. Los defectos de pruebas (#4 en lectura de cultura invariante y #5 en validación de un solo dato) se resolvieron en 11 min en total gracias a los casos borde preparados previamente.
