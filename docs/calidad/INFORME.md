# Informe semanal de calidad N° 28

| | |
|---|---|
| **Fecha** | 2026-12-16 07:21 UTC |
| **Semana de datos** | 2026-12-07 |
| **Código evaluado** | 03ec58d |
| **Informe anterior** | N° 27 |
| **Medido según** | SQAP v1.14 |

Autoevaluación automática de la carga semanal: 4 de 5 indicadores de datos dentro de lo aceptable; 1 no conformidades. Los aceptables son los de `metas.json` al crearse el informe; el método está en el SQAP (`docs/calidad/PLAN_DE_CALIDAD.md`).

| Indicador | Tipo | Falla | Aceptable | Estado | Lectura |
|---|---|---|---|---|---|
| Pruebas de datos dbt superadas | datos | 0 % | 0 % | Cumple | Dentro de lo aceptable: no afecta. |
| Precios con comparación válida | datos | 1,80 % | 3 % | Cumple | Dentro de lo aceptable: no afecta. |
| Filas rechazadas | datos | 0,01 % | 1 % | Cumple | Dentro de lo aceptable: no afecta. |
| Regiones o canales ausentes | datos | 0 | 0 | Cumple | Dentro de lo aceptable: no afecta. |
| Precios atípicos de la semana | datos | 0,30 % | 0,25 % | Urgente | Supera lo aceptable por poco: necesita atención. Ver los precios apartados en Calidad y auditoría; si la causa es la fuente, registrarla como incidente externo. Indicador de datos en modo aviso: todavía no bloquea la publicación. |

Cada informe se guarda en `docs/calidad/informes/semanales/` y no se edita: un error se corrige en el informe siguiente. Los informes C-1 a C-7 de `docs/calidad/informes/` son la serie de construcción, cerrada.
