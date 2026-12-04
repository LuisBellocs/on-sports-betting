# Resultados del modelo

**Versión vigente:** [modelo-20261204-1049](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261204-1049)  
**Entrenado:** 2026-12-04 10:49 · **Datos hasta:** 2026-12-02 · **Partidos:** 1221 · **Métrica de forma:** xg

Descarga el modelo de esta versión, o de cualquier versión anterior, en la página de [versiones](https://github.com/LuisBellocs/on-sports-betting/releases).

## En pocas palabras

- **Over 2.5 contra el cierre del mercado:** sin diferencia significativa (log-loss 0.6688 contra 0.6618, p = 0.116).
- **1X2 contra el cierre del mercado:** el mercado es mejor (log-loss 0.9823 contra 0.9591, p < 0.001).
- **Sesgo del over 2.5 en prueba:** el modelo esperaba 51.8% y ocurrió 53.0%.
- **Contra la versión anterior (modelo-20261201-2320):** log-loss over 2.5 mejoró (-0.0030).
- **Estrategia de apuestas en el periodo de prueba:** 77 apuestas, ganancia +14.7 unidades sobre un bankroll de 1,000 (rendimiento 3.2% sobre lo apostado, CLV 1.1%). **Todavía no es estadísticamente significativa** (p = 0.65): con estos datos aún puede ser suerte. [Ver el backtest](historial/backtest/backtest.md).
- **Consenso entre modelos:** RegresionPoisson + DixonColes + GradientBoosting + Bayesiano — alerta SIN_CONSENSO.

Todas las métricas se miden en el 30 % más reciente de los partidos, reentrenando jornada a jornada. Más bajo es mejor.

## Métricas por modelo

| Modelo | Log-loss marcador | Log-loss over 2.5 | Brier over 2.5 | Log-loss 1X2 | RPS 1X2 |
|---|---|---|---|---|---|
| DixonColes | 2.8997 | 0.6770 | 0.2420 | 0.9834 | 0.2045 |
| RegresionPoisson | 2.8912 | 0.6746 | 0.2413 | 0.9892 | 0.2061 |
| GradientBoosting | 2.9094 | 0.6807 | 0.2434 | 0.9987 | 0.2075 |
| Bayesiano | 2.8959 | 0.6775 | 0.2421 | 0.9952 | 0.2057 |
| Ensamble | 2.8740 | 0.6688 | 0.2382 | 0.9823 | 0.2027 |
| Base (promedio liga) | 3.0026 | 0.6959 | 0.2514 | 1.0602 | 0.2283 |
| Mercado apertura |  | 0.6643 | 0.2362 | 0.9632 | 0.1976 |
| Mercado cierre |  | 0.6618 | 0.2352 | 0.9591 | 0.1964 |

## Ensamble contra el mercado (mismos partidos)

| Mercado | Métrica | Partidos | Ensamble | Mercado | Diferencia | p (Wilcoxon) | Veredicto |
|---|---|---|---|---|---|---|---|
| Mercado apertura | Log-loss over 2.5 | 385 | 0.6688 | 0.6643 | +0.0045 | 0.495 | sin diferencia significativa |
| Mercado apertura | Brier over 2.5 | 385 | 0.2382 | 0.2362 | +0.0019 | 0.581 | sin diferencia significativa |
| Mercado apertura | Log-loss 1X2 | 385 | 0.9823 | 0.9632 | +0.0191 | < 0.001 | el mercado es mejor |
| Mercado apertura | RPS 1X2 | 385 | 0.2027 | 0.1976 | +0.0051 | < 0.001 | el mercado es mejor |
| Mercado cierre | Log-loss over 2.5 | 385 | 0.6688 | 0.6618 | +0.0070 | 0.116 | sin diferencia significativa |
| Mercado cierre | Brier over 2.5 | 385 | 0.2382 | 0.2352 | +0.0030 | 0.149 | sin diferencia significativa |
| Mercado cierre | Log-loss 1X2 | 385 | 0.9823 | 0.9591 | +0.0232 | < 0.001 | el mercado es mejor |
| Mercado cierre | RPS 1X2 | 385 | 0.2027 | 0.1964 | +0.0063 | < 0.001 | el mercado es mejor |

## Estrategia de apuestas (backtest)

Simulación jornada a jornada del portafolio en el periodo de prueba (2025-11-30 a 2026-12-02), con cuotas de apertura y peso del modelo 0.3.

| Apuestas | Aciertos | Ganancia | Rendimiento | Caída máxima | CLV medio | P(terminar en ganancia) |
|---|---|---|---|---|---|---|
| 77 | 28.6% | +14.7 | 3.2% | 6.0% | 1.1% | 57.7% |

![Evolución del capital](historial/backtest/backtest.png)

Detalle, sensibilidad al peso del modelo y todas las apuestas: [historial/backtest/backtest.md](historial/backtest/backtest.md).

## Calibrador de goles

Factor que multiplica los goles esperados de cada modelo (1 = sin corrección).

| DixonColes | RegresionPoisson | GradientBoosting | Bayesiano |
|---|---|---|---|
| 1.050 | 1.012 | 1.068 | 1.082 |

## Calibración del over 2.5 (ensamble)

| Tramo | Partidos | Probabilidad media | Frecuencia real |
|---|---|---|---|
| (0.25, 0.3] | 2 | 28.9% | 50.0% |
| (0.3, 0.35] | 9 | 32.9% | 44.4% |
| (0.35, 0.4] | 33 | 37.8% | 24.2% |
| (0.4, 0.45] | 50 | 42.8% | 50.0% |
| (0.45, 0.5] | 84 | 47.6% | 48.8% |
| (0.5, 0.55] | 82 | 52.4% | 54.9% |
| (0.55, 0.6] | 51 | 57.1% | 52.9% |
| (0.6, 0.65] | 34 | 62.3% | 64.7% |
| (0.65, 0.7] | 16 | 67.4% | 87.5% |
| (0.7, 0.75] | 16 | 72.8% | 68.8% |
| (0.75, 0.8] | 6 | 77.4% | 66.7% |
| (0.8, 0.85] | 2 | 82.3% | 100.0% |

## Aciertos del over/under 2.5 en predicciones reales

![Aciertos acumulados del over/under 2.5](historial/aciertos_over25.png)

Cada partido predicho suma un punto si el modelo acertó: over cuando dijo más de 50 % y hubo 3 o más goles, o under en cualquier otro caso. Los resultados salen de `datos/`. Detalle partido a partido: [historial/aciertos_over25.csv](historial/aciertos_over25.csv).

## Historial de versiones

| Versión | Entrenado | Datos hasta | Partidos | Log-loss marcador | Log-loss over 2.5 | Cierre over 2.5 | Log-loss 1X2 | Over 2.5 esperado / real |
|---|---|---|---|---|---|---|---|---|
| [modelo-20261204-1049](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261204-1049) | 2026-12-04 10:49 | 2026-12-02 | 1221 | 2.8740 | 0.6688 | 0.6618 | 0.9823 | 51.8% / 53.0% |
| [modelo-20261201-2320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261201-2320) | 2026-12-01 23:20 | 2026-11-30 | 1219 | 2.8774 | 0.6718 | 0.6636 | 0.9841 | 51.7% / 52.9% |
| [modelo-20261124-1320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261124-1320) | 2026-11-24 13:20 | 2026-11-23 | 1209 | 2.8561 | 0.6752 | 0.6656 | 0.9769 | 51.4% / 52.5% |
| [modelo-20261109-2156](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261109-2156) | 2026-11-09 21:56 | 2026-11-08 | 1199 | 2.8546 | 0.6773 | 0.6662 | 0.9784 | 51.4% / 52.4% |
