# Postmortem - Programa 2

Metodología: PSP1.

## Resultados

| Métrica | Valor |
|---|---:|
| LOC estimadas | 420 |
| LOC reales preliminares | 444 |
| LLOC | 206 |
| Diferencia de tamaño | +24 LOC |
| Desviación | +5,71 % |
| Tiempo reportado | 237 minutos |
| Productividad preliminar | 112,4 LOC/h |

## Pruebas

- 9 pruebas automatizadas aprobadas.
- 4 pruebas funcionales aprobadas.
- Compilación sin errores ni advertencias.

## Defectos

Se corrigió un defecto de sintaxis en LocCounter y se revisó el conteo de clases anidadas.

El total de defectos debe verificarse con PSP Tracker.

## Evaluación

La planificación y el diseño tomaron más tiempo del previsto.
Las pruebas requirieron menos tiempo.

El tamaño superó la estimación inicial en 24 LOC.

El conteo fue realizado con el propio Programa 2 y no cuenta con una verificación independiente completa.
Las métricas deben conciliarse con PSP Tracker.
