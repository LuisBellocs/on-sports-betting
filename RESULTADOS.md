# Resultados del modelo

**Versión vigente:** [modelo-20261201-2320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261201-2320)  
**Entrenado:** 2026-12-01 23:20 · **Datos hasta:** 2026-11-30 · **Partidos:** 1219 · **Métrica de forma:** xg

Descarga el modelo de esta versión, o de cualquier versión anterior, en la página de [versiones](https://github.com/LuisBellocs/on-sports-betting/releases).

## En pocas palabras

- **Over 2.5 contra el cierre del mercado:** sin diferencia significativa (log-loss 0.6718 contra 0.6636, p = 0.091).
- **1X2 contra el cierre del mercado:** el mercado es mejor (log-loss 0.9841 contra 0.9620, p < 0.001).
- **Sesgo del over 2.5 en prueba:** el modelo esperaba 51.7% y ocurrió 52.9%.
- **Contra la versión anterior (modelo-20261124-1320):** log-loss over 2.5 mejoró (-0.0034).
- **Estrategia de apuestas en el periodo de prueba:** 84 apuestas, ganancia +46.4 unidades sobre un bankroll de 1,000 (rendimiento 9.5% sobre lo apostado, CLV 0.4%). **Todavía no es estadísticamente significativa** (p = 0.48): con estos datos aún puede ser suerte. [Ver el backtest](historial/backtest/backtest.md).
- **Consenso entre modelos:** RegresionPoisson + DixonColes + GradientBoosting + Bayesiano — alerta SIN_CONSENSO.

Todas las métricas se miden en el 30 % más reciente de los partidos, reentrenando jornada a jornada. Más bajo es mejor.

## Métricas por modelo

| Modelo | Log-loss marcador | Log-loss over 2.5 | Brier over 2.5 | Log-loss 1X2 | RPS 1X2 |
|---|---|---|---|---|---|
| DixonColes | 2.9017 | 0.6793 | 0.2431 | 0.9858 | 0.2052 |
| RegresionPoisson | 2.8938 | 0.6764 | 0.2422 | 0.9928 | 0.2071 |
| GradientBoosting | 2.9204 | 0.6870 | 0.2464 | 0.9974 | 0.2067 |
| Bayesiano | 2.8984 | 0.6799 | 0.2433 | 0.9982 | 0.2065 |
| Ensamble | 2.8774 | 0.6718 | 0.2396 | 0.9841 | 0.2032 |
| Base (promedio liga) | 3.0010 | 0.6960 | 0.2514 | 1.0608 | 0.2284 |
| Mercado apertura |  | 0.6661 | 0.2371 | 0.9660 | 0.1984 |
| Mercado cierre |  | 0.6636 | 0.2360 | 0.9620 | 0.1973 |

## Ensamble contra el mercado (mismos partidos)

| Mercado | Métrica | Partidos | Ensamble | Mercado | Diferencia | p (Wilcoxon) | Veredicto |
|---|---|---|---|---|---|---|---|
| Mercado apertura | Log-loss over 2.5 | 384 | 0.6718 | 0.6661 | +0.0057 | 0.426 | sin diferencia significativa |
| Mercado apertura | Brier over 2.5 | 384 | 0.2396 | 0.2371 | +0.0025 | 0.504 | sin diferencia significativa |
| Mercado apertura | Log-loss 1X2 | 384 | 0.9841 | 0.9660 | +0.0181 | < 0.001 | el mercado es mejor |
| Mercado apertura | RPS 1X2 | 384 | 0.2032 | 0.1984 | +0.0047 | < 0.001 | el mercado es mejor |
| Mercado cierre | Log-loss over 2.5 | 384 | 0.6718 | 0.6636 | +0.0082 | 0.091 | sin diferencia significativa |
| Mercado cierre | Brier over 2.5 | 384 | 0.2396 | 0.2360 | +0.0036 | 0.122 | sin diferencia significativa |
| Mercado cierre | Log-loss 1X2 | 384 | 0.9841 | 0.9620 | +0.0221 | < 0.001 | el mercado es mejor |
| Mercado cierre | RPS 1X2 | 384 | 0.2032 | 0.1973 | +0.0059 | < 0.001 | el mercado es mejor |

## Estrategia de apuestas (backtest)

Simulación jornada a jornada del portafolio en el periodo de prueba (2025-11-30 a 2026-11-30), con cuotas de apertura y peso del modelo 0.3.

| Apuestas | Aciertos | Ganancia | Rendimiento | Caída máxima | CLV medio | P(terminar en ganancia) |
|---|---|---|---|---|---|---|
| 84 | 31.0% | +46.4 | 9.5% | 5.3% | 0.4% | 72.7% |

![Evolución del capital](historial/backtest/backtest.png)

Detalle, sensibilidad al peso del modelo y todas las apuestas: [historial/backtest/backtest.md](historial/backtest/backtest.md).

## Calibrador de goles

Factor que multiplica los goles esperados de cada modelo (1 = sin corrección).

| DixonColes | RegresionPoisson | GradientBoosting | Bayesiano |
|---|---|---|---|
| 1.055 | 1.017 | 1.068 | 1.085 |

## Calibración del over 2.5 (ensamble)

| Tramo | Partidos | Probabilidad media | Frecuencia real |
|---|---|---|---|
| (0.25, 0.3] | 2 | 29.0% | 50.0% |
| (0.3, 0.35] | 9 | 33.1% | 22.2% |
| (0.35, 0.4] | 31 | 37.7% | 32.3% |
| (0.4, 0.45] | 54 | 42.8% | 50.0% |
| (0.45, 0.5] | 81 | 47.6% | 45.7% |
| (0.5, 0.55] | 83 | 52.4% | 59.0% |
| (0.55, 0.6] | 53 | 57.1% | 52.8% |
| (0.6, 0.65] | 34 | 62.4% | 61.8% |
| (0.65, 0.7] | 15 | 67.7% | 86.7% |
| (0.7, 0.75] | 15 | 72.8% | 66.7% |
| (0.75, 0.8] | 4 | 76.6% | 75.0% |
| (0.8, 0.85] | 3 | 82.0% | 66.7% |

## Aciertos del over/under 2.5 en predicciones reales

![Aciertos acumulados del over/under 2.5](historial/aciertos_over25.png)

Cada partido predicho suma un punto si el modelo acertó: over cuando dijo más de 50 % y hubo 3 o más goles, o under en cualquier otro caso. Los resultados salen de `datos/`. Detalle partido a partido: [historial/aciertos_over25.csv](historial/aciertos_over25.csv).

## Historial de versiones

| Versión | Entrenado | Datos hasta | Partidos | Log-loss marcador | Log-loss over 2.5 | Cierre over 2.5 | Log-loss 1X2 | Over 2.5 esperado / real |
|---|---|---|---|---|---|---|---|---|
| [modelo-20261201-2320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261201-2320) | 2026-12-01 23:20 | 2026-11-30 | 1219 | 2.8774 | 0.6718 | 0.6636 | 0.9841 | 51.7% / 52.9% |
| [modelo-20261124-1320](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261124-1320) | 2026-11-24 13:20 | 2026-11-23 | 1209 | 2.8561 | 0.6752 | 0.6656 | 0.9769 | 51.4% / 52.5% |
| [modelo-20261109-2156](https://github.com/LuisBellocs/on-sports-betting/releases/tag/modelo-20261109-2156) | 2026-11-09 21:56 | 2026-11-08 | 1199 | 2.8546 | 0.6773 | 0.6662 | 0.9784 | 51.4% / 52.4% |
