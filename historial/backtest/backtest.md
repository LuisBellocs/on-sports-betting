# Backtest de la estrategia de apuestas

Periodo: **2025-11-30 a 2026-11-30** (42 jornadas, 384 partidos). Cada jornada se predijo con el modelo reentrenado solo con partidos anteriores, y se apostó con las **cuotas de apertura** promedio del mercado (las disponibles días antes del partido).

Reglas: bankroll inicial 1,000, Kelly 0.25, VE mínimo 3%, peso del modelo 0.3, máximo 5% por apuesta y 25% por jornada, cuotas entre 1.3 y 6.0. El filtro del intervalo no se aplica aquí (no hay remuestreos guardados del periodo de prueba), así que el backtest es algo más permisivo que el portafolio real.

## Resultado con Kelly fraccional

| Medida | Valor |
|---|---|
| Apuestas | 84 |
| Aciertos | 31.0% |
| Total apostado | 487.73 |
| **Ganancia** | **+46.35** (capital final 1,046.35) |
| Rendimiento sobre lo apostado (yield) | +9.5% |
| Caída máxima desde un pico (drawdown) | 5.3% |
| Probabilidad de terminar en ganancia (remuestreo de jornadas) | 72.7% |
| CLV medio (cuota tomada contra cuota de cierre) | +0.4% |
| Apuestas con mejor cuota que el cierre | 46.4% |

El **CLV** es la mejor señal de habilidad a largo plazo: si las cuotas que tomas suelen ser mejores que las de cierre, el mercado terminó moviéndose hacia tu predicción.

![Evolución del capital](backtest.png)

## ¿Existe algún umbral de VE rentable? (apuesta fija de 1 unidad)

| VE mínimo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor (rendimiento > 0) |
|---|---|---|---|---|---|
| 0% | 761 | 39.2% | -8.9% | -67.5 | 0.979 |
| 2% | 647 | 38.5% | -8.9% | -57.3 | 0.967 |
| 5% | 479 | 37.8% | -6.0% | -28.8 | 0.847 |
| 10% | 310 | 35.2% | -5.0% | -15.6 | 0.741 |
| 15% | 202 | 34.2% | -3.9% | -7.8 | 0.650 |

Un p-valor menor a 0.05 indicaría que la ganancia probablemente no es suerte. Si ningún umbral lo logra, la estrategia todavía no ha demostrado ventaja sobre el mercado.

## ¿Cuánto confiar en el modelo frente al mercado? (apuesta fija, VE usado ≥ 3%)

VE usado = peso × VE del modelo + (1 − peso) × VE según el mercado. Un peso bajo solo apuesta cuando el modelo discrepa del mercado de forma marcada.

| Peso del modelo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor |
|---|---|---|---|---|---|
| 1 | 591 | 37.4% | -9.3% | -55.2 | 0.966 |
| 0.5 | 255 | 34.5% | -3.6% | -9.1 | 0.655 |
| 0.3 (actual) | 85 | 30.6% | +0.9% | +0.7 | 0.480 |
| 0.2 | 20 | 50.0% | +77.9% | +15.6 | 0.034 |
| 0.1 | 0 | | | | |

Cuidado: elegir el peso mirando esta tabla es ajustar al pasado; trátala como orientación, no como prueba de ventaja.

## Por mercado

| Mercado | Apuestas | Apostado | Ganancia |
|---|---|---|---|
| 1X2 | 56 | 263.99 | +59.13 |
| Hándicap asiático | 10 | 120.77 | -32.69 |
| Over/Under 2.5 | 18 | 102.98 | +19.91 |

Limitación: los pesos del ensamble se eligieron con este mismo periodo de prueba; como son casi iguales entre modelos, el efecto es pequeño, pero el resultado real puede ser algo peor.
