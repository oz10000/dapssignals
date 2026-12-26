# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-26T12:36:07.615978+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.4000** (≥0.55 = predictor útil)
- Base rate test: 0.1667
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 54.17% | 0.00% | 0.75 | 2.00 |
| **STANDARD** | 0.450 | 50.00% | 0.00% | 1.62 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | ALGO/USDT | 0.774 | OPHELIA | 21:00 | CONTINUACIÓN | ❌ |
| 2 | LTC/USDT | 0.761 | OPHELIA | 21:00 | CONTINUACIÓN | ❌ |
| 3 | BTC/USDT | 0.710 | OPHELIA | 05:10 | CONTINUACIÓN | ❌ |
| 4 | VET/USDT | 0.701 | OPHELIA | 23:20 | CONTINUACIÓN | ❌ |
| 5 | VET/USDT | 0.694 | OPHELIA | 00:55 | CONTINUACIÓN | ✅ |
| 6 | VET/USDT | 0.691 | OPHELIA | 22:00 | CONTINUACIÓN | ✅ |
| 7 | BNB/USDT | 0.684 | OPHELIA | 05:05 | CONTINUACIÓN | ❌ |
| 8 | VET/USDT | 0.681 | OPHELIA | 21:05 | CONTINUACIÓN | ✅ |
| 9 | VET/USDT | 0.680 | OPHELIA | 21:25 | CONTINUACIÓN | ✅ |
| 10 | VET/USDT | 0.655 | OPHELIA | 22:10 | CONTINUACIÓN | ✅ |
| 11 | VET/USDT | 0.654 | OPHELIA | 00:30 | CONTINUACIÓN | ❌ |
| 12 | VET/USDT | 0.629 | OPHELIA | 00:20 | CONTINUACIÓN | ✅ |
| 13 | VET/USDT | 0.628 | OPHELIA | 23:35 | CONTINUACIÓN | ✅ |
| 14 | VET/USDT | 0.627 | OPHELIA | 05:25 | CONTINUACIÓN | ✅ |
| 15 | VET/USDT | 0.622 | OPHELIA | 04:25 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.4685%

## 6. Modelo Temporal

- Trades/día promedio: 1.96
- Intervalo medio: 924.2 min
- Distribución: {'LONG': 55}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 6 |
| 05:00 | 4 |
| 21:00 | 10 |
| 22:00 | 14 |
| 23:00 | 6 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 55 | 43.64% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0349309587404933 |
| median_final | 1.0344925549500894 |
| p5_final | 1.010702976855956 |
| p95_final | 1.060405288584119 |
| mean_max_dd | 0.006517289690055728 |
| p95_max_dd | 0.01158776979260931 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 96 < 100
- ❌ AUC test bajo: 0.400 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 54.2%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-26 05:10:00 | BTC/USDT | OPHELIA | 0.710 | LONG | 0.010% | -0.116% | 5m | ❌ |
| 2026-12-26 05:05:00 | BNB/USDT | OPHELIA | 0.684 | LONG | 0.052% | -0.086% | 5m | ❌ |
| 2026-12-25 22:25:00 | LDO/USDT | STANDARD | 0.512 | LONG | 0.226% | 0.000% | 5m | ✅ |
| 2026-12-25 21:00:00 | LTC/USDT | OPHELIA | 0.761 | LONG | 0.047% | -0.095% | 5m | ❌ |
| 2026-12-25 21:00:00 | ALGO/USDT | OPHELIA | 0.774 | LONG | 0.073% | -0.174% | 5m | ❌ |
| 2026-12-25 18:30:00 | APT/USDT | STANDARD | 0.524 | LONG | 0.369% | -0.085% | 5m | ❌ |
| 2026-12-25 18:25:00 | SOL/USDT | STANDARD | 0.509 | LONG | 0.278% | -0.098% | 5m | ❌ |
| 2026-12-25 18:05:00 | ALGO/USDT | STANDARD | 0.540 | LONG | 0.000% | -0.451% | 5m | ❌ |
| 2026-12-25 17:00:00 | LDO/USDT | STANDARD | 0.512 | LONG | 0.000% | -0.184% | 10m | ❌ |
| 2026-12-24 01:10:00 | VET/USDT | OPHELIA | 0.598 | LONG | 0.000% | -0.118% | 5m | ❌ |
| 2026-12-23 05:05:00 | VET/USDT | STANDARD | 0.471 | LONG | 0.329% | 0.000% | 15m | ✅ |
| 2026-12-23 01:10:00 | VET/USDT | STANDARD | 0.470 | LONG | 0.000% | -0.281% | 5m | ❌ |
| 2026-12-22 04:25:00 | VET/USDT | OPHELIA | 0.622 | LONG | 0.465% | 0.000% | 5m | ✅ |
| 2026-12-22 00:30:00 | VET/USDT | STANDARD | 0.487 | LONG | 0.000% | -0.254% | 5m | ❌ |
| 2026-12-21 00:55:00 | VET/USDT | OPHELIA | 0.694 | LONG | 0.882% | 0.000% | 10m | ✅ |
| 2026-12-19 22:25:00 | VET/USDT | OPHELIA | 0.599 | LONG | 0.402% | -0.719% | 5m | ❌ |
| 2026-12-19 21:25:00 | VET/USDT | OPHELIA | 0.680 | LONG | 1.631% | 0.000% | 5m | ✅ |
| 2026-12-18 21:05:00 | VET/USDT | OPHELIA | 0.681 | LONG | 0.375% | 0.000% | 10m | ✅ |
| 2026-12-17 22:30:00 | VET/USDT | STANDARD | 0.531 | LONG | 0.578% | 0.000% | 15m | ✅ |
| 2026-12-16 22:35:00 | VET/USDT | OPHELIA | 0.599 | LONG | 0.290% | -0.053% | 5m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.