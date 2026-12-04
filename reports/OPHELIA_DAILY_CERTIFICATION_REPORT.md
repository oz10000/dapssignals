# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-04T14:26:05.316934+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.5263** (≥0.55 = predictor útil)
- Base rate test: 0.0500
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 50.00% | 0.00% | 1.00 | 2.00 |
| **STANDARD** | 0.450 | 22.22% | 0.00% | 4.50 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | NEAR/USDT | 0.879 | OPHELIA | 03:35 | CONTINUACIÓN | ❌ |
| 2 | AAVE/USDT | 0.842 | OPHELIA | 03:35 | CONTINUACIÓN | ❌ |
| 3 | NEAR/USDT | 0.791 | OPHELIA | 18:55 | CONTINUACIÓN | ❌ |
| 4 | SEI/USDT | 0.735 | OPHELIA | 18:50 | CONTINUACIÓN | ✅ |
| 5 | APT/USDT | 0.549 | STANDARD | 03:35 | CONTINUACIÓN | ❌ |
| 6 | AVAX/USDT | 0.540 | STANDARD | 19:30 | CONTINUACIÓN | ❌ |
| 7 | PEPE/USDT | 0.537 | STANDARD | 18:50 | CONTINUACIÓN | ❌ |
| 8 | ALGO/USDT | 0.536 | STANDARD | 21:35 | CONTINUACIÓN | ✅ |
| 9 | OP/USDT | 0.534 | STANDARD | 19:00 | CONTINUACIÓN | ✅ |
| 10 | DOGE/USDT | 0.533 | STANDARD | 21:20 | CONTINUACIÓN | ✅ |
| 11 | ARB/USDT | 0.524 | STANDARD | 00:30 | CONTINUACIÓN | ❌ |
| 12 | BNB/USDT | 0.481 | STANDARD | 03:40 | CONTINUACIÓN | ❌ |
| 13 | PEPE/USDT | 0.477 | STANDARD | 00:25 | CONTINUACIÓN | ❌ |
| 14 | VET/USDT | 0.475 | STANDARD | 03:40 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.9921%

## 6. Modelo Temporal

- Trades/día promedio: 7.0
- Intervalo medio: 58.9 min
- Distribución: {'LONG': 14}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 2 |
| 03:00 | 5 |
| 18:00 | 3 |
| 19:00 | 2 |
| 21:00 | 2 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 14 | 28.57% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0068724460611471 |
| median_final | 1.0058357000043796 |
| p5_final | 0.9759812357662859 |
| p95_final | 1.0410215180746256 |
| mean_max_dd | 0.015073309060138826 |
| p95_max_dd | 0.02829565592924557 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 45 < 100
- ❌ Test insuficiente: 20 < 40
- ❌ AUC test bajo: 0.526 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 50.0%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-04 03:40:00 | BNB/USDT | STANDARD | 0.481 | LONG | 0.021% | -1.110% | 5m | ❌ |
| 2026-12-04 03:40:00 | VET/USDT | STANDARD | 0.475 | LONG | 0.000% | -0.503% | 5m | ❌ |
| 2026-12-04 03:35:00 | NEAR/USDT | OPHELIA | 0.879 | LONG | 0.659% | -0.928% | 10m | ❌ |
| 2026-12-04 03:35:00 | AAVE/USDT | OPHELIA | 0.842 | LONG | 0.077% | -0.309% | 5m | ❌ |
| 2026-12-04 03:35:00 | APT/USDT | STANDARD | 0.549 | LONG | 0.265% | -0.847% | 10m | ❌ |
| 2026-12-04 00:30:00 | ARB/USDT | STANDARD | 0.524 | LONG | 0.124% | -0.340% | 5m | ❌ |
| 2026-12-04 00:25:00 | PEPE/USDT | STANDARD | 0.477 | LONG | 0.337% | -0.392% | 15m | ❌ |
| 2026-12-03 21:35:00 | ALGO/USDT | STANDARD | 0.536 | LONG | 1.042% | -0.042% | 5m | ✅ |
| 2026-12-03 21:20:00 | DOGE/USDT | STANDARD | 0.533 | LONG | 0.544% | -0.123% | 5m | ✅ |
| 2026-12-03 19:30:00 | AVAX/USDT | STANDARD | 0.540 | LONG | 0.220% | -0.377% | 5m | ❌ |
| 2026-12-03 19:00:00 | OP/USDT | STANDARD | 0.534 | LONG | 0.983% | 0.000% | 10m | ✅ |
| 2026-12-03 18:55:00 | NEAR/USDT | OPHELIA | 0.791 | LONG | 0.401% | -0.545% | 10m | ❌ |
| 2026-12-03 18:50:00 | SEI/USDT | OPHELIA | 0.735 | LONG | 1.226% | -0.058% | 20m | ✅ |
| 2026-12-03 18:50:00 | PEPE/USDT | STANDARD | 0.537 | LONG | 1.108% | -0.468% | 90m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.