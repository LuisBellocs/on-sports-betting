# Backtest de la estrategia de apuestas

Periodo: **2025-12-14 a 2026-12-21** (43 jornadas, 394 partidos). Cada jornada se predijo con el modelo reentrenado solo con partidos anteriores, y se apostó con las **cuotas de apertura** promedio del mercado (las disponibles días antes del partido).

Reglas: bankroll inicial 1,000, Kelly 0.25, VE mínimo 3%, peso del modelo 0.3, máximo 5% por apuesta y 25% por jornada, cuotas entre 1.3 y 6.0. El filtro del intervalo no se aplica aquí (no hay remuestreos guardados del periodo de prueba), así que el backtest es algo más permisivo que el portafolio real.

## Resultado con Kelly fraccional

| Medida | Valor |
|---|---|
| Apuestas | 77 |
| Aciertos | 29.9% |
| Total apostado | 467.81 |
| **Ganancia** | **+5.63** (capital final 1,005.63) |
| Rendimiento sobre lo apostado (yield) | +1.2% |
| Caída máxima desde un pico (drawdown) | 7.4% |
| Probabilidad de terminar en ganancia (remuestreo de jornadas) | 52.4% |
| CLV medio (cuota tomada contra cuota de cierre) | +0.5% |
| Apuestas con mejor cuota que el cierre | 46.8% |

El **CLV** es la mejor señal de habilidad a largo plazo: si las cuotas que tomas suelen ser mejores que las de cierre, el mercado terminó moviéndose hacia tu predicción.

![Evolución del capital](backtest.png)

## ¿Existe algún umbral de VE rentable? (apuesta fija de 1 unidad)

| VE mínimo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor (rendimiento > 0) |
|---|---|---|---|---|---|
| 0% | 768 | 37.9% | -11.3% | -87.0 | 0.995 |
| 2% | 639 | 36.9% | -11.1% | -70.9 | 0.988 |
| 5% | 470 | 35.7% | -10.4% | -48.7 | 0.959 |
| 10% | 312 | 34.6% | -8.9% | -27.7 | 0.879 |
| 15% | 204 | 33.8% | -5.8% | -11.8 | 0.721 |

Un p-valor menor a 0.05 indicaría que la ganancia probablemente no es suerte. Si ningún umbral lo logra, la estrategia todavía no ha demostrado ventaja sobre el mercado.

## ¿Cuánto confiar en el modelo frente al mercado? (apuesta fija, VE usado ≥ 3%)

VE usado = peso × VE del modelo + (1 − peso) × VE según el mercado. Un peso bajo solo apuesta cuando el modelo discrepa del mercado de forma marcada.

| Peso del modelo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor |
|---|---|---|---|---|---|
| 1 | 586 | 36.3% | -12.2% | -71.3 | 0.991 |
| 0.5 | 249 | 32.5% | -10.5% | -26.2 | 0.886 |
| 0.3 (actual) | 80 | 28.7% | -10.0% | -8.0 | 0.716 |
| 0.2 | 20 | 40.0% | +41.5% | +8.3 | 0.160 |
| 0.1 | 0 | | | | |

Cuidado: elegir el peso mirando esta tabla es ajustar al pasado; trátala como orientación, no como prueba de ventaja.

## Por mercado

| Mercado | Apuestas | Apostado | Ganancia |
|---|---|---|---|
| 1X2 | 50 | 247.41 | +29.79 |
| Hándicap asiático | 12 | 141.82 | -36.22 |
| Over/Under 2.5 | 15 | 78.58 | +12.07 |

Limitación: los pesos del ensamble se eligieron con este mismo periodo de prueba; como son casi iguales entre modelos, el efecto es pequeño, pero el resultado real puede ser algo peor.
