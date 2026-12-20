# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-20T11:45:04.359329+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.3182** (≥0.55 = predictor útil)
- Base rate test: 0.2667
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 25.00% | 0.00% | 1.33 | 2.00 |
| **STANDARD** | 0.450 | 40.00% | 20.00% | 3.33 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | VET/USDT | 0.700 | OPHELIA | 00:25 | CONTINUACIÓN | ✅ |
| 2 | VET/USDT | 0.668 | OPHELIA | 22:25 | CONTINUACIÓN | ❌ |
| 3 | ADA/USDT | 0.611 | OPHELIA | 06:00 | CONTINUACIÓN | ❌ |
| 4 | LINK/USDT | 0.595 | OPHELIA | 00:55 | CONTINUACIÓN | ❌ |
| 5 | OP/USDT | 0.547 | STANDARD | 18:40 | CONTINUACIÓN | ✅ |
| 6 | ATOM/USDT | 0.542 | STANDARD | 03:00 | CONTINUACIÓN | ✅ |
| 7 | CRV/USDT | 0.529 | STANDARD | 03:05 | CONTINUACIÓN | ❌ |
| 8 | AAVE/USDT | 0.528 | STANDARD | 16:05 | REVERSIÓN | ✅ |
| 9 | INJ/USDT | 0.527 | STANDARD | 03:10 | CONTINUACIÓN | ❌ |
| 10 | LTC/USDT | 0.525 | STANDARD | 17:45 | CONTINUACIÓN | ❌ |
| 11 | ARB/USDT | 0.523 | STANDARD | 18:05 | CONTINUACIÓN | ❌ |
| 12 | INJ/USDT | 0.522 | STANDARD | 00:55 | CONTINUACIÓN | ❌ |
| 13 | SEI/USDT | 0.521 | STANDARD | 01:45 | CONTINUACIÓN | ✅ |
| 14 | ETH/USDT | 0.519 | STANDARD | 18:35 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.5007%

## 6. Modelo Temporal

- Trades/día promedio: 7.0
- Intervalo medio: 147.9 min
- Distribución: {'LONG': 14}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 3 |
| 03:00 | 3 |
| 16:00 | 1 |
| 17:00 | 1 |
| 18:00 | 3 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 13 | 38.46% |
| REVERSIÓN | 1 | 100.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0078494033881122 |
| median_final | 1.0076024291134762 |
| p5_final | 0.9948673663094342 |
| p95_final | 1.021149294573931 |
| mean_max_dd | 0.004894656415142256 |
| p95_max_dd | 0.009585231280690705 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 68 < 100
- ❌ Test insuficiente: 30 < 40
- ❌ AUC test bajo: 0.318 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 25.0%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-20 06:00:00 | ADA/USDT | OPHELIA | 0.611 | LONG | 0.000% | -0.302% | 5m | ❌ |
| 2026-12-20 03:10:00 | INJ/USDT | STANDARD | 0.527 | LONG | 0.020% | -0.138% | 5m | ❌ |
| 2026-12-20 03:05:00 | CRV/USDT | STANDARD | 0.529 | LONG | 0.223% | -0.149% | 30m | ❌ |
| 2026-12-20 03:00:00 | ATOM/USDT | STANDARD | 0.542 | LONG | 0.311% | 0.000% | 30m | ✅ |
| 2026-12-20 01:45:00 | SEI/USDT | STANDARD | 0.521 | LONG | 0.225% | -0.032% | 5m | ✅ |
| 2026-12-20 00:55:00 | LINK/USDT | OPHELIA | 0.595 | LONG | 0.025% | -0.153% | 5m | ❌ |
| 2026-12-20 00:55:00 | INJ/USDT | STANDARD | 0.522 | LONG | 0.000% | -0.157% | 5m | ❌ |
| 2026-12-19 22:25:00 | VET/USDT | OPHELIA | 0.668 | LONG | 0.402% | -0.719% | 5m | ❌ |
| 2026-12-19 18:40:00 | OP/USDT | STANDARD | 0.547 | LONG | 0.422% | 0.000% | 5m | ✅ |
| 2026-12-19 18:35:00 | ETH/USDT | STANDARD | 0.519 | LONG | 0.326% | -0.068% | 10m | ✅ |
| 2026-12-19 18:05:00 | ARB/USDT | STANDARD | 0.523 | LONG | 0.810% | -0.156% | 5m | ❌ |
| 2026-12-19 17:45:00 | LTC/USDT | STANDARD | 0.525 | LONG | 0.068% | -0.340% | 5m | ❌ |
| 2026-12-19 16:05:00 | AAVE/USDT | STANDARD | 0.528 | LONG | 0.315% | -0.021% | 20m | ✅ |
| 2026-12-19 00:25:00 | VET/USDT | OPHELIA | 0.700 | LONG | 1.748% | -0.383% | 120m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.