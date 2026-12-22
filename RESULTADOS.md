# Resultados del modelo

**Versión vigente:** [modelo-20261222-0929](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261222-0929)  
**Entrenado:** 2026-12-22 09:29 · **Datos hasta:** 2026-12-21 · **Partidos:** 1252 · **Métrica de forma:** xg

Descarga el modelo de esta versión, o de cualquier versión anterior, en la página de [versiones](https://github.com/LuisBellocs/on-sports-betting/releases).

## En pocas palabras

- **Over 2.5 contra el cierre del mercado:** sin diferencia significativa (log-loss 0.6660 contra 0.6573, p = 0.073).
- **1X2 contra el cierre del mercado:** el mercado es mejor (log-loss 0.9736 contra 0.9483, p < 0.001).
- **Sesgo del over 2.5 en prueba:** el modelo esperaba 52.6% y ocurrió 54.6%.
- **Contra la versión anterior (modelo-20261215-2123):** log-loss over 2.5 mejoró (-0.0036).
- **Estrategia de apuestas en el periodo de prueba:** 77 apuestas, ganancia +5.6 unidades sobre un bankroll de 1,000 (rendimiento 1.2% sobre lo apostado, CLV 0.5%). **Todavía no es estadísticamente significativa** (p = 0.72): con estos datos aún puede ser suerte. [Ver el backtest](historial/backtest/backtest.md).
- **Consenso entre modelos:** RegresionPoisson + DixonColes + GradientBoosting + Bayesiano — alerta SIN_CONSENSO.

Todas las métricas se miden en el 30 % más reciente de los partidos, reentrenando jornada a jornada. Más bajo es mejor.

## Métricas por modelo

| Modelo | Log-loss marcador | Log-loss over 2.5 | Brier over 2.5 | Log-loss 1X2 | RPS 1X2 |
|---|---|---|---|---|---|
| DixonColes | 2.9414 | 0.6731 | 0.2402 | 0.9768 | 0.2012 |
| RegresionPoisson | 2.9252 | 0.6702 | 0.2394 | 0.9815 | 0.2027 |
| GradientBoosting | 2.9402 | 0.6780 | 0.2425 | 0.9833 | 0.2025 |
| Bayesiano | 2.9341 | 0.6750 | 0.2409 | 0.9866 | 0.2016 |
| Ensamble | 2.9114 | 0.6660 | 0.2369 | 0.9736 | 0.1989 |
| Base (promedio liga) | 3.0661 | 0.6974 | 0.2521 | 1.0620 | 0.2278 |
| Mercado apertura |  | 0.6594 | 0.2340 | 0.9537 | 0.1936 |
| Mercado cierre |  | 0.6573 | 0.2331 | 0.9483 | 0.1920 |

## Ensamble contra el mercado (mismos partidos)

| Mercado | Métrica | Partidos | Ensamble | Mercado | Diferencia | p (Wilcoxon) | Veredicto |
|---|---|---|---|---|---|---|---|
| Mercado apertura | Log-loss over 2.5 | 394 | 0.6660 | 0.6594 | +0.0067 | 0.276 | sin diferencia significativa |
| Mercado apertura | Brier over 2.5 | 394 | 0.2369 | 0.2340 | +0.0029 | 0.340 | sin diferencia significativa |
| Mercado apertura | Log-loss 1X2 | 394 | 0.9736 | 0.9537 | +0.0200 | < 0.001 | el mercado es mejor |
| Mercado apertura | RPS 1X2 | 394 | 0.1989 | 0.1936 | +0.0053 | < 0.001 | el mercado es mejor |
| Mercado cierre | Log-loss over 2.5 | 394 | 0.6660 | 0.6573 | +0.0087 | 0.073 | sin diferencia significativa |
| Mercado cierre | Brier over 2.5 | 394 | 0.2369 | 0.2331 | +0.0038 | 0.093 | sin diferencia significativa |
| Mercado cierre | Log-loss 1X2 | 394 | 0.9736 | 0.9483 | +0.0254 | < 0.001 | el mercado es mejor |
| Mercado cierre | RPS 1X2 | 394 | 0.1989 | 0.1920 | +0.0070 | < 0.001 | el mercado es mejor |

## Estrategia de apuestas (backtest)

Simulación jornada a jornada del portafolio en el periodo de prueba (2025-12-14 a 2026-12-21), con cuotas de apertura y peso del modelo 0.3.

| Apuestas | Aciertos | Ganancia | Rendimiento | Caída máxima | CLV medio | P(terminar en ganancia) |
|---|---|---|---|---|---|---|
| 77 | 29.9% | +5.6 | 1.2% | 7.4% | 0.5% | 52.4% |

![Evolución del capital](historial/backtest/backtest.png)

Detalle, sensibilidad al peso del modelo y todas las apuestas: [historial/backtest/backtest.md](historial/backtest/backtest.md).

## Calibrador de goles

Factor que multiplica los goles esperados de cada modelo (1 = sin corrección).

| DixonColes | RegresionPoisson | GradientBoosting | Bayesiano |
|---|---|---|---|
| 1.088 | 1.056 | 1.092 | 1.111 |

## Calibración del over 2.5 (ensamble)

| Tramo | Partidos | Probabilidad media | Frecuencia real |
|---|---|---|---|
| (0.25, 0.3] | 1 | 29.0% | 100.0% |
| (0.3, 0.35] | 8 | 32.4% | 37.5% |
| (0.35, 0.4] | 30 | 37.7% | 33.3% |
| (0.4, 0.45] | 45 | 42.8% | 44.4% |
| (0.45, 0.5] | 86 | 47.7% | 54.7% |
| (0.5, 0.55] | 86 | 52.4% | 51.2% |
| (0.55, 0.6] | 55 | 57.4% | 52.7% |
| (0.6, 0.65] | 35 | 62.1% | 68.6% |
| (0.65, 0.7] | 18 | 67.0% | 77.8% |
| (0.7, 0.75] | 19 | 72.4% | 78.9% |
| (0.75, 0.8] | 7 | 76.8% | 57.1% |
| (0.8, 0.85] | 4 | 82.3% | 100.0% |

## Aciertos del over/under 2.5 en predicciones reales

![Aciertos acumulados del over/under 2.5](historial/aciertos_over25.png)

Cada partido predicho suma un punto si el modelo acertó: over cuando dijo más de 50 % y hubo 3 o más goles, o under en cualquier otro caso. Los resultados salen de `datos/`. Detalle partido a partido: [historial/aciertos_over25.csv](historial/aciertos_over25.csv).

## Historial de versiones

| Versión | Entrenado | Datos hasta | Partidos | Log-loss marcador | Log-loss over 2.5 | Cierre over 2.5 | Log-loss 1X2 | Over 2.5 esperado / real |
|---|---|---|---|---|---|---|---|---|
| [modelo-20261222-0929](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261222-0929) | 2026-12-22 09:29 | 2026-12-21 | 1252 | 2.9114 | 0.6660 | 0.6573 | 0.9736 | 52.6% / 54.6% |
| [modelo-20261215-2123](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261215-2123) | 2026-12-15 21:23 | 2026-12-14 | 1242 | 2.9097 | 0.6696 | 0.6634 | 0.9802 | 52.4% / 54.5% |
| [modelo-20261211-1920](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261211-1920) | 2026-12-11 19:20 | 2026-12-07 | 1232 | 2.9114 | 0.6704 | 0.6620 | 0.9791 | 52.1% / 54.4% |
| [modelo-20261208-1359](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261208-1359) | 2026-12-08 13:59 | 2026-12-07 | 1231 | 2.9032 | 0.6708 | 0.6614 | 0.9792 | 52.1% / 54.1% |
| [modelo-20261204-1049](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261204-1049) | 2026-12-04 10:49 | 2026-12-02 | 1221 | 2.8740 | 0.6688 | 0.6618 | 0.9823 | 51.8% / 53.0% |
| [modelo-20261201-2320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261201-2320) | 2026-12-01 23:20 | 2026-11-30 | 1219 | 2.8774 | 0.6718 | 0.6636 | 0.9841 | 51.7% / 52.9% |
| [modelo-20261124-1320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261124-1320) | 2026-11-24 13:20 | 2026-11-23 | 1209 | 2.8561 | 0.6752 | 0.6656 | 0.9769 | 51.4% / 52.5% |
| [modelo-20261109-2156](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261109-2156) | 2026-11-09 21:56 | 2026-11-08 | 1199 | 2.8546 | 0.6773 | 0.6662 | 0.9784 | 51.4% / 52.4% |
