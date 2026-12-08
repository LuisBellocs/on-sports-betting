# Resultados del modelo

**Versión vigente:** [modelo-20261208-1359](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261208-1359)  
**Entrenado:** 2026-12-08 13:59 · **Datos hasta:** 2026-12-07 · **Partidos:** 1231 · **Métrica de forma:** xg

Descarga el modelo de esta versión, o de cualquier versión anterior, en la página de [versiones](https://github.com/LuisBellocs/on-sports-betting/releases).

## En pocas palabras

- **Over 2.5 contra el cierre del mercado:** el mercado es mejor (log-loss 0.6708 contra 0.6614, p = 0.043).
- **1X2 contra el cierre del mercado:** el mercado es mejor (log-loss 0.9792 contra 0.9559, p < 0.001).
- **Sesgo del over 2.5 en prueba:** el modelo esperaba 52.1% y ocurrió 54.1%.
- **Contra la versión anterior (modelo-20261204-1049):** log-loss over 2.5 empeoró (+0.0020).
- **Estrategia de apuestas en el periodo de prueba:** 78 apuestas, ganancia +25.7 unidades sobre un bankroll de 1,000 (rendimiento 5.2% sobre lo apostado, CLV 0.6%). **Todavía no es estadísticamente significativa** (p = 0.44): con estos datos aún puede ser suerte. [Ver el backtest](historial/backtest/backtest.md).
- **Consenso entre modelos:** Bayesiano + DixonColes + RegresionPoisson + GradientBoosting — alerta SIN_CONSENSO.

Todas las métricas se miden en el 30 % más reciente de los partidos, reentrenando jornada a jornada. Más bajo es mejor.

## Métricas por modelo

| Modelo | Log-loss marcador | Log-loss over 2.5 | Brier over 2.5 | Log-loss 1X2 | RPS 1X2 |
|---|---|---|---|---|---|
| DixonColes | 2.9262 | 0.6765 | 0.2419 | 0.9790 | 0.2042 |
| RegresionPoisson | 2.9255 | 0.6763 | 0.2421 | 0.9880 | 0.2066 |
| GradientBoosting | 2.9533 | 0.6930 | 0.2490 | 0.9969 | 0.2085 |
| Bayesiano | 2.9205 | 0.6753 | 0.2411 | 0.9901 | 0.2051 |
| Ensamble | 2.9032 | 0.6708 | 0.2393 | 0.9792 | 0.2028 |
| Base (promedio liga) | 3.0383 | 0.6971 | 0.2520 | 1.0571 | 0.2283 |
| Mercado apertura |  | 0.6636 | 0.2360 | 0.9603 | 0.1977 |
| Mercado cierre |  | 0.6614 | 0.2350 | 0.9559 | 0.1963 |

## Ensamble contra el mercado (mismos partidos)

| Mercado | Métrica | Partidos | Ensamble | Mercado | Diferencia | p (Wilcoxon) | Veredicto |
|---|---|---|---|---|---|---|---|
| Mercado apertura | Log-loss over 2.5 | 388 | 0.6708 | 0.6636 | +0.0072 | 0.202 | sin diferencia significativa |
| Mercado apertura | Brier over 2.5 | 388 | 0.2393 | 0.2360 | +0.0033 | 0.255 | sin diferencia significativa |
| Mercado apertura | Log-loss 1X2 | 388 | 0.9792 | 0.9603 | +0.0188 | < 0.001 | el mercado es mejor |
| Mercado apertura | RPS 1X2 | 388 | 0.2028 | 0.1977 | +0.0051 | < 0.001 | el mercado es mejor |
| Mercado cierre | Log-loss over 2.5 | 388 | 0.6708 | 0.6614 | +0.0094 | 0.043 | el mercado es mejor |
| Mercado cierre | Brier over 2.5 | 388 | 0.2393 | 0.2350 | +0.0043 | 0.054 | sin diferencia significativa |
| Mercado cierre | Log-loss 1X2 | 388 | 0.9792 | 0.9559 | +0.0233 | < 0.001 | el mercado es mejor |
| Mercado cierre | RPS 1X2 | 388 | 0.2028 | 0.1963 | +0.0065 | < 0.001 | el mercado es mejor |

## Estrategia de apuestas (backtest)

Simulación jornada a jornada del portafolio en el periodo de prueba (2025-12-06 a 2026-12-07), con cuotas de apertura y peso del modelo 0.3.

| Apuestas | Aciertos | Ganancia | Rendimiento | Caída máxima | CLV medio | P(terminar en ganancia) |
|---|---|---|---|---|---|---|
| 78 | 32.1% | +25.7 | 5.2% | 7.2% | 0.6% | 61.0% |

![Evolución del capital](historial/backtest/backtest.png)

Detalle, sensibilidad al peso del modelo y todas las apuestas: [historial/backtest/backtest.md](historial/backtest/backtest.md).

## Calibrador de goles

Factor que multiplica los goles esperados de cada modelo (1 = sin corrección).

| DixonColes | RegresionPoisson | GradientBoosting | Bayesiano |
|---|---|---|---|
| 1.071 | 1.035 | 1.069 | 1.102 |

## Calibración del over 2.5 (ensamble)

| Tramo | Partidos | Probabilidad media | Frecuencia real |
|---|---|---|---|
| (0.25, 0.3] | 1 | 28.4% | 100.0% |
| (0.3, 0.35] | 11 | 32.6% | 36.4% |
| (0.35, 0.4] | 28 | 37.3% | 28.6% |
| (0.4, 0.45] | 51 | 42.7% | 49.0% |
| (0.45, 0.5] | 84 | 47.6% | 51.2% |
| (0.5, 0.55] | 83 | 52.5% | 55.4% |
| (0.55, 0.6] | 52 | 57.4% | 53.8% |
| (0.6, 0.65] | 34 | 62.2% | 61.8% |
| (0.65, 0.7] | 18 | 67.4% | 83.3% |
| (0.7, 0.75] | 17 | 72.0% | 64.7% |
| (0.75, 0.8] | 7 | 76.5% | 85.7% |
| (0.8, 0.85] | 2 | 83.4% | 100.0% |

## Aciertos del over/under 2.5 en predicciones reales

![Aciertos acumulados del over/under 2.5](historial/aciertos_over25.png)

Cada partido predicho suma un punto si el modelo acertó: over cuando dijo más de 50 % y hubo 3 o más goles, o under en cualquier otro caso. Los resultados salen de `datos/`. Detalle partido a partido: [historial/aciertos_over25.csv](historial/aciertos_over25.csv).

## Historial de versiones

| Versión | Entrenado | Datos hasta | Partidos | Log-loss marcador | Log-loss over 2.5 | Cierre over 2.5 | Log-loss 1X2 | Over 2.5 esperado / real |
|---|---|---|---|---|---|---|---|---|
| [modelo-20261208-1359](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261208-1359) | 2026-12-08 13:59 | 2026-12-07 | 1231 | 2.9032 | 0.6708 | 0.6614 | 0.9792 | 52.1% / 54.1% |
| [modelo-20261204-1049](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261204-1049) | 2026-12-04 10:49 | 2026-12-02 | 1221 | 2.8740 | 0.6688 | 0.6618 | 0.9823 | 51.8% / 53.0% |
| [modelo-20261201-2320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261201-2320) | 2026-12-01 23:20 | 2026-11-30 | 1219 | 2.8774 | 0.6718 | 0.6636 | 0.9841 | 51.7% / 52.9% |
| [modelo-20261124-1320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261124-1320) | 2026-11-24 13:20 | 2026-11-23 | 1209 | 2.8561 | 0.6752 | 0.6656 | 0.9769 | 51.4% / 52.5% |
| [modelo-20261109-2156](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261109-2156) | 2026-11-09 21:56 | 2026-11-08 | 1199 | 2.8546 | 0.6773 | 0.6662 | 0.9784 | 51.4% / 52.4% |
