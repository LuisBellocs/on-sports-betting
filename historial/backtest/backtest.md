# Backtest de la estrategia de apuestas

Periodo: **2025-12-06 a 2026-12-07** (41 jornadas, 388 partidos). Cada jornada se predijo con el modelo reentrenado solo con partidos anteriores, y se apostó con las **cuotas de apertura** promedio del mercado (las disponibles días antes del partido).

Reglas: bankroll inicial 1,000, Kelly 0.25, VE mínimo 3%, peso del modelo 0.3, máximo 5% por apuesta y 25% por jornada, cuotas entre 1.3 y 6.0. El filtro del intervalo no se aplica aquí (no hay remuestreos guardados del periodo de prueba), así que el backtest es algo más permisivo que el portafolio real.

## Resultado con Kelly fraccional

| Medida | Valor |
|---|---|
| Apuestas | 77 |
| Aciertos | 32.5% |
| Total apostado | 496.87 |
| **Ganancia** | **+12.87** (capital final 1,012.87) |
| Rendimiento sobre lo apostado (yield) | +2.6% |
| Caída máxima desde un pico (drawdown) | 7.9% |
| Probabilidad de terminar en ganancia (remuestreo de jornadas) | 55.7% |
| CLV medio (cuota tomada contra cuota de cierre) | +0.3% |
| Apuestas con mejor cuota que el cierre | 45.5% |

El **CLV** es la mejor señal de habilidad a largo plazo: si las cuotas que tomas suelen ser mejores que las de cierre, el mercado terminó moviéndose hacia tu predicción.

![Evolución del capital](backtest.png)

## ¿Existe algún umbral de VE rentable? (apuesta fija de 1 unidad)

| VE mínimo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor (rendimiento > 0) |
|---|---|---|---|---|---|
| 0% | 758 | 38.7% | -8.9% | -67.1 | 0.978 |
| 2% | 623 | 37.4% | -9.3% | -58.0 | 0.968 |
| 5% | 452 | 35.2% | -12.0% | -54.1 | 0.978 |
| 10% | 287 | 35.5% | -6.4% | -18.4 | 0.789 |
| 15% | 192 | 33.9% | -4.8% | -9.3 | 0.680 |

Un p-valor menor a 0.05 indicaría que la ganancia probablemente no es suerte. Si ningún umbral lo logra, la estrategia todavía no ha demostrado ventaja sobre el mercado.

## ¿Cuánto confiar en el modelo frente al mercado? (apuesta fija, VE usado ≥ 3%)

VE usado = peso × VE del modelo + (1 − peso) × VE según el mercado. Un peso bajo solo apuesta cuando el modelo discrepa del mercado de forma marcada.

| Peso del modelo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor |
|---|---|---|---|---|---|
| 1 | 554 | 36.1% | -11.3% | -62.6 | 0.983 |
| 0.5 | 237 | 35.4% | -6.2% | -14.8 | 0.759 |
| 0.3 (actual) | 80 | 31.2% | +4.2% | +3.3 | 0.411 |
| 0.2 | 26 | 26.9% | -5.8% | -1.5 | 0.571 |
| 0.1 | 0 | | | | |

Cuidado: elegir el peso mirando esta tabla es ajustar al pasado; trátala como orientación, no como prueba de ventaja.

## Por mercado

| Mercado | Apuestas | Apostado | Ganancia |
|---|---|---|---|
| 1X2 | 50 | 266.74 | +50.64 |
| Hándicap asiático | 12 | 146.17 | -53.95 |
| Over/Under 2.5 | 15 | 83.97 | +16.18 |

Limitación: los pesos del ensamble se eligieron con este mismo periodo de prueba; como son casi iguales entre modelos, el efecto es pequeño, pero el resultado real puede ser algo peor.
