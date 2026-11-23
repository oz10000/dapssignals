# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-11-23T17:32:55.410972+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.8889** (≥0.55 = predictor útil)
- Base rate test: 0.3333
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 0.00% | 0.00% | 0.00 | 0.00 |
| **STANDARD** | 0.450 | 66.67% | 80.00% | 3.00 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | AAVE/USDT | 0.594 | OPHELIA | 00:15 | CONTINUACIÓN | ✅ |
| 2 | CRV/USDT | 0.581 | OPHELIA | 00:10 | CONTINUACIÓN | ❌ |
| 3 | LINK/USDT | 0.550 | STANDARD | 00:15 | CONTINUACIÓN | ✅ |
| 4 | SOL/USDT | 0.549 | STANDARD | 00:10 | CONTINUACIÓN | ❌ |
| 5 | LDO/USDT | 0.547 | STANDARD | 00:05 | REVERSIÓN | ✅ |
| 6 | INJ/USDT | 0.547 | STANDARD | 00:10 | CONTINUACIÓN | ❌ |
| 7 | ATOM/USDT | 0.547 | STANDARD | 01:55 | CONTINUACIÓN | ✅ |
| 8 | VET/USDT | 0.500 | STANDARD | 05:15 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.2772%

## 6. Modelo Temporal

- Trades/día promedio: 4.0
- Intervalo medio: 310.0 min
- Distribución: {'LONG': 8}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 6 |
| 01:00 | 1 |
| 05:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 7 | 57.14% |
| REVERSIÓN | 1 | 100.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0108512764533637 |
| median_final | 1.0109252283436572 |
| p5_final | 0.9998877330830495 |
| p95_final | 1.0215089773361907 |
| mean_max_dd | 0.002555300015718405 |
| p95_max_dd | 0.005686801075298333 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 40 < 100
- ❌ Test insuficiente: 18 < 40
- ❌ OPHELIA WR test 0.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-11-23 01:55:00 | ATOM/USDT | STANDARD | 0.547 | LONG | 0.253% | 0.000% | 5m | ✅ |
| 2026-11-23 00:15:00 | AAVE/USDT | OPHELIA | 0.594 | LONG | 1.038% | 0.000% | 5m | ✅ |
| 2026-11-23 00:15:00 | LINK/USDT | STANDARD | 0.550 | LONG | 0.938% | -0.011% | 5m | ✅ |
| 2026-11-23 00:10:00 | CRV/USDT | OPHELIA | 0.581 | LONG | 0.000% | -0.222% | 5m | ❌ |
| 2026-11-23 00:10:00 | SOL/USDT | STANDARD | 0.549 | LONG | 0.211% | -0.183% | 5m | ❌ |
| 2026-11-23 00:10:00 | INJ/USDT | STANDARD | 0.547 | LONG | 0.162% | -0.307% | 5m | ❌ |
| 2026-11-23 00:05:00 | LDO/USDT | STANDARD | 0.547 | LONG | 0.680% | 0.000% | 5m | ✅ |
| 2026-11-22 05:15:00 | VET/USDT | STANDARD | 0.500 | LONG | 0.506% | 0.000% | 5m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.