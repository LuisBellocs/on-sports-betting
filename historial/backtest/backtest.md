# Backtest de la estrategia de apuestas

Periodo: **2025-11-30 a 2026-12-02** (42 jornadas, 385 partidos). Cada jornada se predijo con el modelo reentrenado solo con partidos anteriores, y se apostó con las **cuotas de apertura** promedio del mercado (las disponibles días antes del partido).

Reglas: bankroll inicial 1,000, Kelly 0.25, VE mínimo 3%, peso del modelo 0.3, máximo 5% por apuesta y 25% por jornada, cuotas entre 1.3 y 6.0. El filtro del intervalo no se aplica aquí (no hay remuestreos guardados del periodo de prueba), así que el backtest es algo más permisivo que el portafolio real.

## Resultado con Kelly fraccional

| Medida | Valor |
|---|---|
| Apuestas | 77 |
| Aciertos | 28.6% |
| Total apostado | 461.26 |
| **Ganancia** | **+14.72** (capital final 1,014.72) |
| Rendimiento sobre lo apostado (yield) | +3.2% |
| Caída máxima desde un pico (drawdown) | 6.0% |
| Probabilidad de terminar en ganancia (remuestreo de jornadas) | 57.7% |
| CLV medio (cuota tomada contra cuota de cierre) | +1.1% |
| Apuestas con mejor cuota que el cierre | 49.4% |

El **CLV** es la mejor señal de habilidad a largo plazo: si las cuotas que tomas suelen ser mejores que las de cierre, el mercado terminó moviéndose hacia tu predicción.

![Evolución del capital](backtest.png)

## ¿Existe algún umbral de VE rentable? (apuesta fija de 1 unidad)

| VE mínimo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor (rendimiento > 0) |
|---|---|---|---|---|---|
| 0% | 768 | 38.8% | -10.1% | -77.4 | 0.990 |
| 2% | 649 | 38.5% | -9.0% | -58.2 | 0.969 |
| 5% | 481 | 36.6% | -8.5% | -41.0 | 0.928 |
| 10% | 302 | 34.8% | -7.6% | -22.8 | 0.837 |
| 15% | 203 | 32.5% | -9.6% | -19.5 | 0.837 |

Un p-valor menor a 0.05 indicaría que la ganancia probablemente no es suerte. Si ningún umbral lo logra, la estrategia todavía no ha demostrado ventaja sobre el mercado.

## ¿Cuánto confiar en el modelo frente al mercado? (apuesta fija, VE usado ≥ 3%)

VE usado = peso × VE del modelo + (1 − peso) × VE según el mercado. Un peso bajo solo apuesta cuando el modelo discrepa del mercado de forma marcada.

| Peso del modelo | Apuestas | Aciertos | Rendimiento por apuesta | Ganancia (unidades) | p-valor |
|---|---|---|---|---|---|
| 1 | 591 | 38.2% | -7.8% | -46.0 | 0.934 |
| 0.5 | 251 | 34.7% | -6.4% | -16.1 | 0.771 |
| 0.3 (actual) | 78 | 28.2% | -6.9% | -5.4 | 0.649 |
| 0.2 | 19 | 47.4% | +70.1% | +13.3 | 0.057 |
| 0.1 | 0 | | | | |

Cuidado: elegir el peso mirando esta tabla es ajustar al pasado; trátala como orientación, no como prueba de ventaja.

## Por mercado

| Mercado | Apuestas | Apostado | Ganancia |
|---|---|---|---|
| 1X2 | 52 | 255.46 | +20.76 |
| Hándicap asiático | 10 | 118.56 | -33.44 |
| Over/Under 2.5 | 15 | 87.24 | +27.41 |

Limitación: los pesos del ensamble se eligieron con este mismo periodo de prueba; como son casi iguales entre modelos, el efecto es pequeño, pero el resultado real puede ser algo peor.
