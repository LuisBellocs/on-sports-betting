# Resultados del modelo

**Versión vigente:** [modelo-20261215-2123](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261215-2123)  
**Entrenado:** 2026-12-15 21:23 · **Datos hasta:** 2026-12-14 · **Partidos:** 1242 · **Métrica de forma:** xg

Descarga el modelo de esta versión, o de cualquier versión anterior, en la página de [versiones](https://github.com/LuisBellocs/on-sports-betting/releases).

## En pocas palabras

- **Over 2.5 contra el cierre del mercado:** sin diferencia significativa (log-loss 0.6696 contra 0.6634, p = 0.132).
- **1X2 contra el cierre del mercado:** el mercado es mejor (log-loss 0.9802 contra 0.9539, p < 0.001).
- **Sesgo del over 2.5 en prueba:** el modelo esperaba 52.4% y ocurrió 54.5%.
- **Contra la versión anterior (modelo-20261211-1920):** log-loss over 2.5 mejoró (-0.0007).
- **Estrategia de apuestas en el periodo de prueba:** 82 apuestas, ganancia +57.2 unidades sobre un bankroll de 1,000 (rendimiento 11.0% sobre lo apostado, CLV 0.8%). **Todavía no es estadísticamente significativa** (p = 0.53): con estos datos aún puede ser suerte. [Ver el backtest](historial/backtest/backtest.md).
- **Consenso entre modelos:** RegresionPoisson + DixonColes + GradientBoosting + Bayesiano — alerta SIN_CONSENSO.

Todas las métricas se miden en el 30 % más reciente de los partidos, reentrenando jornada a jornada. Más bajo es mejor.

## Métricas por modelo

| Modelo | Log-loss marcador | Log-loss over 2.5 | Brier over 2.5 | Log-loss 1X2 | RPS 1X2 |
|---|---|---|---|---|---|
| DixonColes | 2.9400 | 0.6825 | 0.2447 | 0.9815 | 0.2021 |
| RegresionPoisson | 2.9243 | 0.6740 | 0.2411 | 0.9863 | 0.2035 |
| GradientBoosting | 2.9473 | 0.6824 | 0.2442 | 0.9976 | 0.2061 |
| Bayesiano | 2.9308 | 0.6768 | 0.2419 | 0.9923 | 0.2028 |
| Ensamble | 2.9097 | 0.6696 | 0.2388 | 0.9802 | 0.2004 |
| Base (promedio liga) | 3.0590 | 0.6974 | 0.2521 | 1.0620 | 0.2273 |
| Mercado apertura |  | 0.6650 | 0.2367 | 0.9587 | 0.1948 |
| Mercado cierre |  | 0.6634 | 0.2360 | 0.9539 | 0.1934 |

## Ensamble contra el mercado (mismos partidos)

| Mercado | Métrica | Partidos | Ensamble | Mercado | Diferencia | p (Wilcoxon) | Veredicto |
|---|---|---|---|---|---|---|---|
| Mercado apertura | Log-loss over 2.5 | 391 | 0.6696 | 0.6650 | +0.0046 | 0.353 | sin diferencia significativa |
| Mercado apertura | Brier over 2.5 | 391 | 0.2388 | 0.2367 | +0.0021 | 0.387 | sin diferencia significativa |
| Mercado apertura | Log-loss 1X2 | 391 | 0.9802 | 0.9587 | +0.0216 | < 0.001 | el mercado es mejor |
| Mercado apertura | RPS 1X2 | 391 | 0.2004 | 0.1948 | +0.0056 | < 0.001 | el mercado es mejor |
| Mercado cierre | Log-loss over 2.5 | 391 | 0.6696 | 0.6634 | +0.0062 | 0.132 | sin diferencia significativa |
| Mercado cierre | Brier over 2.5 | 391 | 0.2388 | 0.2360 | +0.0028 | 0.149 | sin diferencia significativa |
| Mercado cierre | Log-loss 1X2 | 391 | 0.9802 | 0.9539 | +0.0263 | < 0.001 | el mercado es mejor |
| Mercado cierre | RPS 1X2 | 391 | 0.2004 | 0.1934 | +0.0070 | < 0.001 | el mercado es mejor |

## Estrategia de apuestas (backtest)

Simulación jornada a jornada del portafolio en el periodo de prueba (2025-12-08 a 2026-12-14), con cuotas de apertura y peso del modelo 0.3.

| Apuestas | Aciertos | Ganancia | Rendimiento | Caída máxima | CLV medio | P(terminar en ganancia) |
|---|---|---|---|---|---|---|
| 82 | 30.5% | +57.2 | 11.0% | 7.4% | 0.8% | 70.1% |

![Evolución del capital](historial/backtest/backtest.png)

Detalle, sensibilidad al peso del modelo y todas las apuestas: [historial/backtest/backtest.md](historial/backtest/backtest.md).

## Calibrador de goles

Factor que multiplica los goles esperados de cada modelo (1 = sin corrección).

| DixonColes | RegresionPoisson | GradientBoosting | Bayesiano |
|---|---|---|---|
| 1.086 | 1.045 | 1.086 | 1.112 |

## Calibración del over 2.5 (ensamble)

| Tramo | Partidos | Probabilidad media | Frecuencia real |
|---|---|---|---|
| (0.25, 0.3] | 1 | 29.9% | 100.0% |
| (0.3, 0.35] | 9 | 32.8% | 33.3% |
| (0.35, 0.4] | 29 | 37.5% | 34.5% |
| (0.4, 0.45] | 52 | 42.9% | 51.9% |
| (0.45, 0.5] | 74 | 47.7% | 48.6% |
| (0.5, 0.55] | 88 | 52.2% | 54.5% |
| (0.55, 0.6] | 59 | 57.1% | 54.2% |
| (0.6, 0.65] | 31 | 62.3% | 64.5% |
| (0.65, 0.7] | 22 | 66.9% | 63.6% |
| (0.7, 0.75] | 15 | 72.1% | 80.0% |
| (0.75, 0.8] | 7 | 76.6% | 85.7% |
| (0.8, 0.85] | 4 | 82.4% | 100.0% |

## Aciertos del over/under 2.5 en predicciones reales

![Aciertos acumulados del over/under 2.5](historial/aciertos_over25.png)

Cada partido predicho suma un punto si el modelo acertó: over cuando dijo más de 50 % y hubo 3 o más goles, o under en cualquier otro caso. Los resultados salen de `datos/`. Detalle partido a partido: [historial/aciertos_over25.csv](historial/aciertos_over25.csv).

## Historial de versiones

| Versión | Entrenado | Datos hasta | Partidos | Log-loss marcador | Log-loss over 2.5 | Cierre over 2.5 | Log-loss 1X2 | Over 2.5 esperado / real |
|---|---|---|---|---|---|---|---|---|
| [modelo-20261215-2123](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261215-2123) | 2026-12-15 21:23 | 2026-12-14 | 1242 | 2.9097 | 0.6696 | 0.6634 | 0.9802 | 52.4% / 54.5% |
| [modelo-20261211-1920](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261211-1920) | 2026-12-11 19:20 | 2026-12-07 | 1232 | 2.9114 | 0.6704 | 0.6620 | 0.9791 | 52.1% / 54.4% |
| [modelo-20261208-1359](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261208-1359) | 2026-12-08 13:59 | 2026-12-07 | 1231 | 2.9032 | 0.6708 | 0.6614 | 0.9792 | 52.1% / 54.1% |
| [modelo-20261204-1049](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261204-1049) | 2026-12-04 10:49 | 2026-12-02 | 1221 | 2.8740 | 0.6688 | 0.6618 | 0.9823 | 51.8% / 53.0% |
| [modelo-20261201-2320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261201-2320) | 2026-12-01 23:20 | 2026-11-30 | 1219 | 2.8774 | 0.6718 | 0.6636 | 0.9841 | 51.7% / 52.9% |
| [modelo-20261124-1320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261124-1320) | 2026-11-24 13:20 | 2026-11-23 | 1209 | 2.8561 | 0.6752 | 0.6656 | 0.9769 | 51.4% / 52.5% |
| [modelo-20261109-2156](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261109-2156) | 2026-11-09 21:56 | 2026-11-08 | 1199 | 2.8546 | 0.6773 | 0.6662 | 0.9784 | 51.4% / 52.4% |
