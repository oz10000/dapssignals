# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-11-28T15:10:56.269509+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.0000** (≥0.55 = predictor útil)
- Base rate test: 0.0526
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 100.00% | 0.00% | 2.00 | 1.50 |
| **STANDARD** | 0.450 | 40.00% | 0.00% | 5.00 | 3.50 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | VET/USDT | 0.762 | OPHELIA | 21:00 | CONTINUACIÓN | ✅ |
| 2 | VET/USDT | 0.761 | OPHELIA | 04:20 | CONTINUACIÓN | ✅ |
| 3 | XRP/USDT | 0.680 | OPHELIA | 03:30 | CONTINUACIÓN | ❌ |
| 4 | ARB/USDT | 0.672 | OPHELIA | 03:55 | CONTINUACIÓN | ❌ |
| 5 | BNB/USDT | 0.541 | STANDARD | 06:55 | REVERSIÓN | ❌ |
| 6 | XRP/USDT | 0.536 | STANDARD | 21:50 | CONTINUACIÓN | ❌ |
| 7 | AAVE/USDT | 0.529 | STANDARD | 04:50 | CONTINUACIÓN | ❌ |
| 8 | SUI/USDT | 0.528 | STANDARD | 01:15 | CONTINUACIÓN | ❌ |
| 9 | LINK/USDT | 0.527 | STANDARD | 20:25 | CONTINUACIÓN | ✅ |
| 10 | LTC/USDT | 0.525 | STANDARD | 19:50 | CONTINUACIÓN | ✅ |
| 11 | SOL/USDT | 0.524 | STANDARD | 09:00 | CONTINUACIÓN | ❌ |
| 12 | BNB/USDT | 0.518 | STANDARD | 21:10 | CONTINUACIÓN | ❌ |
| 13 | ADA/USDT | 0.518 | STANDARD | 08:30 | CONTINUACIÓN | ❌ |
| 14 | AVAX/USDT | 0.514 | STANDARD | 20:55 | REVERSIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.2272%

## 6. Modelo Temporal

- Trades/día promedio: 7.0
- Intervalo medio: 132.3 min
- Distribución: {'LONG': 14}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 03:00 | 2 |
| 04:00 | 2 |
| 19:00 | 1 |
| 20:00 | 2 |
| 21:00 | 3 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 12 | 33.33% |
| REVERSIÓN | 2 | 50.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0012541695968318 |
| median_final | 1.0010653432804908 |
| p5_final | 0.9943696196134421 |
| p95_final | 1.0087822458467657 |
| mean_max_dd | 0.0035385127088872607 |
| p95_max_dd | 0.006753761543590376 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 44 < 100
- ❌ Test insuficiente: 19 < 40
- ❌ AUC test bajo: 0.000 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 100.0%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-11-28 09:00:00 | SOL/USDT | STANDARD | 0.524 | LONG | 0.127% | -0.197% | 10m | ❌ |
| 2026-11-28 08:30:00 | ADA/USDT | STANDARD | 0.518 | LONG | 0.205% | -0.068% | 25m | ❌ |
| 2026-11-28 06:55:00 | BNB/USDT | STANDARD | 0.541 | LONG | 0.015% | -0.080% | 5m | ❌ |
| 2026-11-28 04:50:00 | AAVE/USDT | STANDARD | 0.529 | LONG | 0.064% | -0.149% | 5m | ❌ |
| 2026-11-28 03:55:00 | ARB/USDT | OPHELIA | 0.672 | LONG | 0.142% | -0.283% | 5m | ❌ |
| 2026-11-28 03:30:00 | XRP/USDT | OPHELIA | 0.680 | LONG | 0.021% | -0.158% | 10m | ❌ |
| 2026-11-28 01:15:00 | SUI/USDT | STANDARD | 0.528 | LONG | 0.000% | -0.163% | 5m | ❌ |
| 2026-11-27 21:50:00 | XRP/USDT | STANDARD | 0.536 | LONG | 0.021% | -0.147% | 5m | ❌ |
| 2026-11-27 21:10:00 | BNB/USDT | STANDARD | 0.518 | LONG | 0.085% | -0.063% | 10m | ❌ |
| 2026-11-27 21:00:00 | VET/USDT | OPHELIA | 0.762 | LONG | 0.340% | 0.000% | 10m | ✅ |
| 2026-11-27 20:55:00 | AVAX/USDT | STANDARD | 0.514 | LONG | 0.136% | -0.030% | 5m | ✅ |
| 2026-11-27 20:25:00 | LINK/USDT | STANDARD | 0.527 | LONG | 0.235% | 0.000% | 5m | ✅ |
| 2026-11-27 19:50:00 | LTC/USDT | STANDARD | 0.525 | LONG | 0.404% | -0.045% | 10m | ✅ |
| 2026-11-27 04:20:00 | VET/USDT | OPHELIA | 0.761 | LONG | 0.120% | 0.000% | 15m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.