# Backtest de la estrategia de apuestas

Periodo: **2025-12-08 a 2026-12-14** (39 jornadas, 391 partidos). Cada jornada se predijo con el modelo reentrenado solo con partidos anteriores, y se apostó con las **cuotas de apertura** promedio del mercado (las disponibles días antes del partido).

Reglas: bankroll inicial 1,000, Kelly 0.25, VE mínimo 3%, peso del modelo 0.3, máximo 5% por apuesta y 25% por jornada, cuotas entre 1.3 y 6.0. El filtro del intervalo no se aplica aquí (no hay remuestreos guardados del periodo de prueba), así que el backtest es algo más permisivo que el portafolio real.

## Resultado con Kelly fraccional

| Medida | Valor |
|---|---|
| Apuestas | 82 |
| Aciertos | 30.5% |
| Total apostado | 519.40 |
| **Ganancia** | **+57.18** (capital final 1,057.18) |
| Rendimiento sobre lo apostado (yield) | +11.0% |
| Caída máxima desde un pico (drawdown) | 7.4% |
| Probabilidad de terminar en ganancia (remuestreo de jornadas) | 70.1% |
| CLV medio (cuota tomada contra cuota de cierre) | +0.8% |
| Apuestas con mejor cuota que el cierre | 46.3% |

El **CLV** es la mejor señal de habilidad a largo plazo: si las cuotas que tomas suelen ser mejores que las de cierre, el mercado terminó moviéndose hacia tu predicción.

![Evolución del capital](backtest.png)

## ¿Existe algún umbral de VE rentable? (apuesta fija de 1 unidad)

| VE mínimo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor (rendimiento > 0) |
|---|---|---|---|---|---|
| 0% | 762 | 37.4% | -10.1% | -77.1 | 0.988 |
| 2% | 639 | 37.7% | -8.6% | -55.2 | 0.959 |
| 5% | 486 | 36.2% | -9.2% | -44.6 | 0.941 |
| 10% | 307 | 35.5% | -6.8% | -20.9 | 0.812 |
| 15% | 198 | 32.8% | -9.3% | -18.4 | 0.827 |

Un p-valor menor a 0.05 indicaría que la ganancia probablemente no es suerte. Si ningún umbral lo logra, la estrategia todavía no ha demostrado ventaja sobre el mercado.

## ¿Cuánto confiar en el modelo frente al mercado? (apuesta fija, VE usado ≥ 3%)

VE usado = peso × VE del modelo + (1 − peso) × VE según el mercado. Un peso bajo solo apuesta cuando el modelo discrepa del mercado de forma marcada.

| Peso del modelo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor |
|---|---|---|---|---|---|
| 1 | 592 | 37.2% | -9.0% | -53.2 | 0.958 |
| 0.5 | 242 | 33.9% | -4.0% | -9.6 | 0.666 |
| 0.3 (actual) | 83 | 30.1% | -1.3% | -1.1 | 0.529 |
| 0.2 | 18 | 38.9% | +47.7% | +8.6 | 0.150 |
| 0.1 | 0 | | | | |

Cuidado: elegir el peso mirando esta tabla es ajustar al pasado; trátala como orientación, no como prueba de ventaja.

## Por mercado

| Mercado | Apuestas | Apostado | Ganancia |
|---|---|---|---|
| 1X2 | 52 | 288.70 | +71.85 |
| Hándicap asiático | 11 | 136.47 | -36.97 |
| Over/Under 2.5 | 19 | 94.23 | +22.30 |

Limitación: los pesos del ensamble se eligieron con este mismo periodo de prueba; como son casi iguales entre modelos, el efecto es pequeño, pero el resultado real puede ser algo peor.
