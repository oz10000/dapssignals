# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2027-01-01T14:38:00.603539+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.3438** (≥0.55 = predictor útil)
- Base rate test: 0.3333
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 66.67% | 50.00% | 1.50 | 2.00 |
| **STANDARD** | 0.450 | 50.00% | 40.00% | 4.00 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | WIF/USDT | 0.667 | OPHELIA | 22:00 | CONTINUACIÓN | ❌ |
| 2 | ARB/USDT | 0.642 | OPHELIA | 19:05 | CONTINUACIÓN | ✅ |
| 3 | ALGO/USDT | 0.620 | OPHELIA | 02:55 | CONTINUACIÓN | ✅ |
| 4 | BNB/USDT | 0.575 | OPHELIA | 00:15 | CONTINUACIÓN | ✅ |
| 5 | ETH/USDT | 0.544 | STANDARD | 23:55 | CONTINUACIÓN | ❌ |
| 6 | ETH/USDT | 0.544 | STANDARD | 19:00 | CONTINUACIÓN | ✅ |
| 7 | UNI/USDT | 0.540 | STANDARD | 23:30 | CONTINUACIÓN | ✅ |
| 8 | UNI/USDT | 0.540 | STANDARD | 19:00 | CONTINUACIÓN | ✅ |
| 9 | LTC/USDT | 0.539 | STANDARD | 19:00 | CONTINUACIÓN | ✅ |
| 10 | ATOM/USDT | 0.527 | STANDARD | 03:30 | CONTINUACIÓN | ✅ |
| 11 | ALGO/USDT | 0.527 | STANDARD | 01:25 | CONTINUACIÓN | ❌ |
| 12 | XRP/USDT | 0.526 | STANDARD | 03:35 | CONTINUACIÓN | ❌ |
| 13 | AAVE/USDT | 0.522 | STANDARD | 03:35 | CONTINUACIÓN | ❌ |
| 14 | ADA/USDT | 0.520 | STANDARD | 02:30 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.2836%

## 6. Modelo Temporal

- Trades/día promedio: 7.0
- Intervalo medio: 51.5 min
- Distribución: {'LONG': 14}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 02:00 | 2 |
| 03:00 | 3 |
| 19:00 | 4 |
| 22:00 | 1 |
| 23:00 | 2 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 14 | 57.14% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0160920296654181 |
| median_final | 1.0160508859080384 |
| p5_final | 1.0057837875091757 |
| p95_final | 1.0265464171316585 |
| mean_max_dd | 0.0017538502489436024 |
| p95_max_dd | 0.003356725197553355 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 56 < 100
- ❌ Test insuficiente: 24 < 40
- ❌ AUC test bajo: 0.344 < 0.55
- ❌ OPHELIA WR test 50.0% < 55%
- ❌ Degradación excesiva: 16.7%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2027-01-01 03:35:00 | XRP/USDT | STANDARD | 0.526 | LONG | 0.054% | -0.081% | 5m | ❌ |
| 2027-01-01 03:35:00 | AAVE/USDT | STANDARD | 0.522 | LONG | 0.011% | -0.106% | 5m | ❌ |
| 2027-01-01 03:30:00 | ATOM/USDT | STANDARD | 0.527 | LONG | 0.345% | -0.042% | 10m | ✅ |
| 2027-01-01 02:55:00 | ALGO/USDT | OPHELIA | 0.620 | LONG | 0.250% | -0.009% | 10m | ✅ |
| 2027-01-01 02:30:00 | ADA/USDT | STANDARD | 0.520 | LONG | 0.000% | -0.080% | 5m | ❌ |
| 2027-01-01 01:25:00 | ALGO/USDT | STANDARD | 0.527 | LONG | 0.000% | -0.331% | 10m | ❌ |
| 2027-01-01 00:15:00 | BNB/USDT | OPHELIA | 0.575 | LONG | 0.211% | 0.000% | 10m | ✅ |
| 2026-12-31 23:55:00 | ETH/USDT | STANDARD | 0.544 | LONG | 0.100% | -0.092% | 15m | ❌ |
| 2026-12-31 23:30:00 | UNI/USDT | STANDARD | 0.540 | LONG | 0.521% | 0.000% | 5m | ✅ |
| 2026-12-31 22:00:00 | WIF/USDT | OPHELIA | 0.667 | LONG | 0.000% | -0.258% | 5m | ❌ |
| 2026-12-31 19:05:00 | ARB/USDT | OPHELIA | 0.642 | LONG | 0.336% | -0.094% | 10m | ✅ |
| 2026-12-31 19:00:00 | ETH/USDT | STANDARD | 0.544 | LONG | 0.316% | -0.012% | 5m | ✅ |
| 2026-12-31 19:00:00 | UNI/USDT | STANDARD | 0.540 | LONG | 0.558% | 0.000% | 15m | ✅ |
| 2026-12-31 19:00:00 | LTC/USDT | STANDARD | 0.539 | LONG | 0.299% | 0.000% | 10m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.