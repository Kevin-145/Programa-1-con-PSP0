# Registro de defectos (Defect Recording Log)

* **Programa:** Programa 1 (Media y desviación estándar)
* **Nivel:** PSP0
* **Herramienta de seguimiento:** PSP Tracker
* **Total de defectos registrados:** 5

## Catálogo de defectos

| # | Fecha detección | Hora | Tipo (Estándar PSP) | Fase de inyección | Fase de remoción | Reparación (min) | Defecto origen (Fix Ref.) | Descripción del defecto | Solución aplicada |
|---:|---|---|---|---|---|---:|---|---|---|
| 1 | 19/11/2026 | 16:53 | `20 · Sintaxis` | Código | Compilación | 2 | `— Ninguno —` | Faltó el punto y coma al final de la asignación del puntero `cola.Siguiente` en el método `Agregar` de `ListaEnlazada`. | Se agregó el punto y coma faltante en la línea de asignación del nodo. |
| 2 | 19/11/2026 | 17:00 | `40 · Asignación` | Código | Compilación | 5 | `— Ninguno —` | Se declaró la propiedad `Siguiente` de la clase `Nodo` como tipo `Nodo` no anulable, generando advertencia/error de referencia nula al final de la lista. | Se cambió el tipo de la propiedad `Siguiente` a `Nodo?` para permitir valores nulos en el último nodo. |
| 3 | 19/11/2026 | 16:35 | `80 · Función` | Código | Revisión de Código | 4 | `— Ninguno —` | En el método `DesviacionEstandar` de `CalculadoraEstadistica` (`src/Programa1.Estadistica/Dominio/CalculadoraEstadistica.cs`), la suma de cuadrados se dividía entre `datos.Cantidad` en lugar de `datos.Cantidad - 1`. | Se corrigió el divisor a `(datos.Cantidad - 1)` para calcular la desviación estándar muestral. |
| 4 | 19/11/2026 | 17:18 | `70 · Datos` | Código | Pruebas | 6 | `— Ninguno —` | En el método `Convertir` de `LectorArchivoNumeros` (`src/Programa1.Estadistica/Infraestructura/LectorArchivoNumeros.cs`), `double.TryParse` usaba la cultura regional del sistema (`es-CO`), interpretando `"15.0"` como `150`. | Se pasó `NumberStyles.Float` y `CultureInfo.InvariantCulture` a `double.TryParse` para exigir punto decimal sin depender de la configuración regional. |
| 5 | 19/11/2026 | 17:29 | `60 · Chequeo` | Código | Pruebas | 5 | `— Ninguno —` | En el método `Calcular` de `CalculadoraEstadistica` (`src/Programa1.Estadistica/Dominio/CalculadoraEstadistica.cs`), se invocaba `DesviacionEstandar(datos)` sin verificar `datos.Cantidad >= MinimoParaDesviacion`, provocando una excepción con archivos de un solo dato. | Se agregó la condición ternaria `datos.Cantidad >= MinimoParaDesviacion` para asignar `null` a la desviación cuando `n < 2`. |

## Resumen de reparación por fase de remoción

| Fase de remoción | Defectos eliminados | Tiempo de reparación (min) | Tiempo total de la fase (min) |
|---|---:|---:|---:|
| Revisión de Código | 1 (#3) | 4 | 56 |
| Compilación | 2 (#1, #2) | 7 | 7 |
| Pruebas | 2 (#4, #5) | 11 | 48 |
| **Total** | **5** | **22** | **111** |
