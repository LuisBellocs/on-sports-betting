# Backtest de la estrategia de apuestas

Periodo: **2025-12-06 a 2026-12-07** (41 jornadas, 388 partidos). Cada jornada se predijo con el modelo reentrenado solo con partidos anteriores, y se apostó con las **cuotas de apertura** promedio del mercado (las disponibles días antes del partido).

Reglas: bankroll inicial 1,000, Kelly 0.25, VE mínimo 3%, peso del modelo 0.3, máximo 5% por apuesta y 25% por jornada, cuotas entre 1.3 y 6.0. El filtro del intervalo no se aplica aquí (no hay remuestreos guardados del periodo de prueba), así que el backtest es algo más permisivo que el portafolio real.

## Resultado con Kelly fraccional

| Medida | Valor |
|---|---|
| Apuestas | 78 |
| Aciertos | 32.1% |
| Total apostado | 493.64 |
| **Ganancia** | **+25.65** (capital final 1,025.65) |
| Rendimiento sobre lo apostado (yield) | +5.2% |
| Caída máxima desde un pico (drawdown) | 7.2% |
| Probabilidad de terminar en ganancia (remuestreo de jornadas) | 61.0% |
| CLV medio (cuota tomada contra cuota de cierre) | +0.6% |
| Apuestas con mejor cuota que el cierre | 44.9% |

El **CLV** es la mejor señal de habilidad a largo plazo: si las cuotas que tomas suelen ser mejores que las de cierre, el mercado terminó moviéndose hacia tu predicción.

![Evolución del capital](backtest.png)

## ¿Existe algún umbral de VE rentable? (apuesta fija de 1 unidad)

| VE mínimo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor (rendimiento > 0) |
|---|---|---|---|---|---|
| 0% | 756 | 38.2% | -9.9% | -75.1 | 0.988 |
| 2% | 621 | 37.0% | -11.5% | -71.4 | 0.990 |
| 5% | 472 | 35.0% | -13.3% | -62.9 | 0.989 |
| 10% | 302 | 34.1% | -10.4% | -31.5 | 0.913 |
| 15% | 197 | 34.5% | -4.7% | -9.3 | 0.680 |

Un p-valor menor a 0.05 indicaría que la ganancia probablemente no es suerte. Si ningún umbral lo logra, la estrategia todavía no ha demostrado ventaja sobre el mercado.

## ¿Cuánto confiar en el modelo frente al mercado? (apuesta fija, VE usado ≥ 3%)

VE usado = peso × VE del modelo + (1 − peso) × VE según el mercado. Un peso bajo solo apuesta cuando el modelo discrepa del mercado de forma marcada.

| Peso del modelo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor |
|---|---|---|---|---|---|
| 1 | 566 | 36.4% | -11.9% | -67.6 | 0.989 |
| 0.5 | 242 | 34.7% | -8.6% | -20.9 | 0.840 |
| 0.3 (actual) | 82 | 30.5% | +3.0% | +2.4 | 0.435 |
| 0.2 | 25 | 28.0% | -2.0% | -0.5 | 0.524 |
| 0.1 | 0 | | | | |

Cuidado: elegir el peso mirando esta tabla es ajustar al pasado; trátala como orientación, no como prueba de ventaja.

## Por mercado

| Mercado | Apuestas | Apostado | Ganancia |
|---|---|---|---|
| 1X2 | 50 | 267.87 | +63.55 |
| Hándicap asiático | 13 | 144.92 | -59.01 |
| Over/Under 2.5 | 15 | 80.85 | +21.11 |

Limitación: los pesos del ensamble se eligieron con este mismo periodo de prueba; como son casi iguales entre modelos, el efecto es pequeño, pero el resultado real puede ser algo peor.
