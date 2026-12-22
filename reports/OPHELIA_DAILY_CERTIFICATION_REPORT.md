# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-22T13:36:49.946314+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.4789** (≥0.55 = predictor útil)
- Base rate test: 0.3448
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 100.00% | 0.00% | 2.00 | 1.50 |
| **STANDARD** | 0.450 | 40.00% | 33.33% | 5.00 | 3.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | VET/USDT | 0.935 | OPHELIA | 00:30 | CONTINUACIÓN | ❌ |
| 2 | BTC/USDT | 0.879 | OPHELIA | 00:55 | CONTINUACIÓN | ❌ |
| 3 | VET/USDT | 0.876 | OPHELIA | 02:20 | CONTINUACIÓN | ✅ |
| 4 | VET/USDT | 0.808 | OPHELIA | 01:20 | CONTINUACIÓN | ✅ |
| 5 | ARB/USDT | 0.547 | STANDARD | 20:20 | CONTINUACIÓN | ❌ |
| 6 | ADA/USDT | 0.546 | STANDARD | 19:15 | CONTINUACIÓN | ✅ |
| 7 | DOT/USDT | 0.546 | STANDARD | 18:15 | CONTINUACIÓN | ❌ |
| 8 | DOT/USDT | 0.541 | STANDARD | 01:05 | CONTINUACIÓN | ✅ |
| 9 | SUI/USDT | 0.541 | STANDARD | 18:20 | CONTINUACIÓN | ❌ |
| 10 | LDO/USDT | 0.539 | STANDARD | 00:35 | CONTINUACIÓN | ❌ |
| 11 | SEI/USDT | 0.539 | STANDARD | 18:25 | CONTINUACIÓN | ❌ |
| 12 | OP/USDT | 0.528 | STANDARD | 01:15 | CONTINUACIÓN | ❌ |
| 13 | ATOM/USDT | 0.512 | STANDARD | 06:15 | CONTINUACIÓN | ❌ |
| 14 | ALGO/USDT | 0.489 | STANDARD | 00:30 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.4563%

## 6. Modelo Temporal

- Trades/día promedio: 7.0
- Intervalo medio: 144.6 min
- Distribución: {'LONG': 14}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 4 |
| 01:00 | 3 |
| 02:00 | 1 |
| 18:00 | 3 |
| 19:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 14 | 28.57% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.00804984556139 |
| median_final | 1.0074584074224637 |
| p5_final | 0.993199065411292 |
| p95_final | 1.0256228065336175 |
| mean_max_dd | 0.0052523165508213095 |
| p95_max_dd | 0.009643451075998496 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 66 < 100
- ❌ Test insuficiente: 29 < 40
- ❌ AUC test bajo: 0.479 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 100.0%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-22 06:15:00 | ATOM/USDT | STANDARD | 0.512 | LONG | 0.000% | -0.550% | 5m | ❌ |
| 2026-12-22 01:15:00 | OP/USDT | STANDARD | 0.528 | LONG | 0.269% | -0.404% | 20m | ❌ |
| 2026-12-22 01:05:00 | DOT/USDT | STANDARD | 0.541 | LONG | 0.362% | -0.036% | 10m | ✅ |
| 2026-12-22 00:55:00 | BTC/USDT | OPHELIA | 0.879 | LONG | 0.054% | -0.191% | 5m | ❌ |
| 2026-12-22 00:35:00 | LDO/USDT | STANDARD | 0.539 | LONG | 0.000% | -0.392% | 5m | ❌ |
| 2026-12-22 00:30:00 | VET/USDT | OPHELIA | 0.935 | LONG | 0.000% | -0.254% | 5m | ❌ |
| 2026-12-22 00:30:00 | ALGO/USDT | STANDARD | 0.489 | LONG | 0.133% | -0.215% | 10m | ❌ |
| 2026-12-21 20:20:00 | ARB/USDT | STANDARD | 0.547 | LONG | 0.039% | -0.202% | 5m | ❌ |
| 2026-12-21 19:15:00 | ADA/USDT | STANDARD | 0.546 | LONG | 0.557% | -0.080% | 20m | ✅ |
| 2026-12-21 18:25:00 | SEI/USDT | STANDARD | 0.539 | LONG | 0.000% | -0.406% | 5m | ❌ |
| 2026-12-21 18:20:00 | SUI/USDT | STANDARD | 0.541 | LONG | 0.000% | -0.160% | 5m | ❌ |
| 2026-12-21 18:15:00 | DOT/USDT | STANDARD | 0.546 | LONG | 0.236% | -0.109% | 15m | ❌ |
| 2026-12-21 02:20:00 | VET/USDT | OPHELIA | 0.876 | LONG | 0.868% | 0.000% | 5m | ✅ |
| 2026-12-21 01:20:00 | VET/USDT | OPHELIA | 0.808 | LONG | 0.974% | 0.000% | 10m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.