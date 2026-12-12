# Resultados del modelo

**Versión vigente:** [modelo-20261211-1920](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261211-1920)  
**Entrenado:** 2026-12-11 19:20 · **Datos hasta:** 2026-12-07 · **Partidos:** 1232 · **Métrica de forma:** xg

Descarga el modelo de esta versión, o de cualquier versión anterior, en la página de [versiones](https://github.com/LuisBellocs/on-sports-betting/releases).

## En pocas palabras

- **Over 2.5 contra el cierre del mercado:** sin diferencia significativa (log-loss 0.6704 contra 0.6620, p = 0.068).
- **1X2 contra el cierre del mercado:** el mercado es mejor (log-loss 0.9791 contra 0.9569, p < 0.001).
- **Sesgo del over 2.5 en prueba:** el modelo esperaba 52.1% y ocurrió 54.4%.
- **Contra la versión anterior (modelo-20261208-1359):** log-loss over 2.5 mejoró (-0.0005).
- **Estrategia de apuestas en el periodo de prueba:** 77 apuestas, ganancia +12.9 unidades sobre un bankroll de 1,000 (rendimiento 2.6% sobre lo apostado, CLV 0.3%). **Todavía no es estadísticamente significativa** (p = 0.41): con estos datos aún puede ser suerte. [Ver el backtest](historial/backtest/backtest.md).
- **Consenso entre modelos:** Bayesiano + DixonColes + RegresionPoisson + GradientBoosting — alerta SIN_CONSENSO.

Todas las métricas se miden en el 30 % más reciente de los partidos, reentrenando jornada a jornada. Más bajo es mejor.

## Métricas por modelo

| Modelo | Log-loss marcador | Log-loss over 2.5 | Brier over 2.5 | Log-loss 1X2 | RPS 1X2 |
|---|---|---|---|---|---|
| DixonColes | 2.9371 | 0.6768 | 0.2420 | 0.9806 | 0.2048 |
| RegresionPoisson | 2.9353 | 0.6760 | 0.2419 | 0.9888 | 0.2070 |
| GradientBoosting | 2.9494 | 0.6898 | 0.2479 | 0.9929 | 0.2067 |
| Bayesiano | 2.9290 | 0.6750 | 0.2410 | 0.9906 | 0.2053 |
| Ensamble | 2.9114 | 0.6704 | 0.2391 | 0.9791 | 0.2028 |
| Base (promedio liga) | 3.0491 | 0.6973 | 0.2521 | 1.0581 | 0.2286 |
| Mercado apertura |  | 0.6639 | 0.2361 | 0.9616 | 0.1981 |
| Mercado cierre |  | 0.6620 | 0.2353 | 0.9569 | 0.1967 |

## Ensamble contra el mercado (mismos partidos)

| Mercado | Métrica | Partidos | Ensamble | Mercado | Diferencia | p (Wilcoxon) | Veredicto |
|---|---|---|---|---|---|---|---|
| Mercado apertura | Log-loss over 2.5 | 388 | 0.6704 | 0.6639 | +0.0065 | 0.238 | sin diferencia significativa |
| Mercado apertura | Brier over 2.5 | 388 | 0.2391 | 0.2361 | +0.0030 | 0.284 | sin diferencia significativa |
| Mercado apertura | Log-loss 1X2 | 388 | 0.9791 | 0.9616 | +0.0176 | < 0.001 | el mercado es mejor |
| Mercado apertura | RPS 1X2 | 388 | 0.2028 | 0.1981 | +0.0046 | < 0.001 | el mercado es mejor |
| Mercado cierre | Log-loss over 2.5 | 388 | 0.6704 | 0.6620 | +0.0084 | 0.068 | sin diferencia significativa |
| Mercado cierre | Brier over 2.5 | 388 | 0.2391 | 0.2353 | +0.0038 | 0.082 | sin diferencia significativa |
| Mercado cierre | Log-loss 1X2 | 388 | 0.9791 | 0.9569 | +0.0222 | < 0.001 | el mercado es mejor |
| Mercado cierre | RPS 1X2 | 388 | 0.2028 | 0.1967 | +0.0061 | < 0.001 | el mercado es mejor |

## Estrategia de apuestas (backtest)

Simulación jornada a jornada del portafolio en el periodo de prueba (2025-12-06 a 2026-12-07), con cuotas de apertura y peso del modelo 0.3.

| Apuestas | Aciertos | Ganancia | Rendimiento | Caída máxima | CLV medio | P(terminar en ganancia) |
|---|---|---|---|---|---|---|
| 77 | 32.5% | +12.9 | 2.6% | 7.9% | 0.3% | 55.7% |

![Evolución del capital](historial/backtest/backtest.png)

Detalle, sensibilidad al peso del modelo y todas las apuestas: [historial/backtest/backtest.md](historial/backtest/backtest.md).

## Calibrador de goles

Factor que multiplica los goles esperados de cada modelo (1 = sin corrección).

| DixonColes | RegresionPoisson | GradientBoosting | Bayesiano |
|---|---|---|---|
| 1.072 | 1.038 | 1.084 | 1.106 |

## Calibración del over 2.5 (ensamble)

| Tramo | Partidos | Probabilidad media | Frecuencia real |
|---|---|---|---|
| (0.25, 0.3] | 2 | 29.3% | 50.0% |
| (0.3, 0.35] | 11 | 33.5% | 36.4% |
| (0.35, 0.4] | 26 | 37.5% | 34.6% |
| (0.4, 0.45] | 53 | 42.7% | 49.1% |
| (0.45, 0.5] | 82 | 47.7% | 48.8% |
| (0.5, 0.55] | 81 | 52.4% | 56.8% |
| (0.55, 0.6] | 58 | 57.4% | 55.2% |
| (0.6, 0.65] | 30 | 62.4% | 60.0% |
| (0.65, 0.7] | 19 | 67.2% | 84.2% |
| (0.7, 0.75] | 18 | 72.1% | 66.7% |
| (0.75, 0.8] | 5 | 76.7% | 80.0% |
| (0.8, 0.85] | 3 | 82.8% | 100.0% |

## Aciertos del over/under 2.5 en predicciones reales

![Aciertos acumulados del over/under 2.5](historial/aciertos_over25.png)

Cada partido predicho suma un punto si el modelo acertó: over cuando dijo más de 50 % y hubo 3 o más goles, o under en cualquier otro caso. Los resultados salen de `datos/`. Detalle partido a partido: [historial/aciertos_over25.csv](historial/aciertos_over25.csv).

## Historial de versiones

| Versión | Entrenado | Datos hasta | Partidos | Log-loss marcador | Log-loss over 2.5 | Cierre over 2.5 | Log-loss 1X2 | Over 2.5 esperado / real |
|---|---|---|---|---|---|---|---|---|
| [modelo-20261211-1920](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261211-1920) | 2026-12-11 19:20 | 2026-12-07 | 1232 | 2.9114 | 0.6704 | 0.6620 | 0.9791 | 52.1% / 54.4% |
| [modelo-20261208-1359](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261208-1359) | 2026-12-08 13:59 | 2026-12-07 | 1231 | 2.9032 | 0.6708 | 0.6614 | 0.9792 | 52.1% / 54.1% |
| [modelo-20261204-1049](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261204-1049) | 2026-12-04 10:49 | 2026-12-02 | 1221 | 2.8740 | 0.6688 | 0.6618 | 0.9823 | 51.8% / 53.0% |
| [modelo-20261201-2320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261201-2320) | 2026-12-01 23:20 | 2026-11-30 | 1219 | 2.8774 | 0.6718 | 0.6636 | 0.9841 | 51.7% / 52.9% |
| [modelo-20261124-1320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261124-1320) | 2026-11-24 13:20 | 2026-11-23 | 1209 | 2.8561 | 0.6752 | 0.6656 | 0.9769 | 51.4% / 52.5% |
| [modelo-20261109-2156](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261109-2156) | 2026-11-09 21:56 | 2026-11-08 | 1199 | 2.8546 | 0.6773 | 0.6662 | 0.9784 | 51.4% / 52.4% |
