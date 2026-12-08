# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-08T17:46:40.385873+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.7857** (≥0.55 = predictor útil)
- Base rate test: 0.1765
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 50.00% | 50.00% | 2.00 | 2.00 |
| **STANDARD** | 0.450 | 40.00% | 40.00% | 5.00 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | DOGE/USDT | 0.810 | OPHELIA | 01:30 | CONTINUACIÓN | ❌ |
| 2 | WIF/USDT | 0.766 | OPHELIA | 03:00 | CONTINUACIÓN | ✅ |
| 3 | VET/USDT | 0.710 | OPHELIA | 22:40 | CONTINUACIÓN | ✅ |
| 4 | DOT/USDT | 0.614 | OPHELIA | 23:45 | CONTINUACIÓN | ❌ |
| 5 | ETC/USDT | 0.541 | STANDARD | 03:20 | CONTINUACIÓN | ❌ |
| 6 | VET/USDT | 0.538 | STANDARD | 12:55 | CONTINUACIÓN | ❌ |
| 7 | ARB/USDT | 0.531 | STANDARD | 23:30 | CONTINUACIÓN | ❌ |
| 8 | AAVE/USDT | 0.531 | STANDARD | 00:50 | CONTINUACIÓN | ❌ |
| 9 | SOL/USDT | 0.527 | STANDARD | 00:45 | CONTINUACIÓN | ❌ |
| 10 | ETH/USDT | 0.511 | STANDARD | 03:30 | CONTINUACIÓN | ❌ |
| 11 | AAVE/USDT | 0.505 | STANDARD | 02:50 | CONTINUACIÓN | ❌ |
| 12 | XRP/USDT | 0.478 | STANDARD | 23:10 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.4819%

## 6. Modelo Temporal

- Trades/día promedio: 6.0
- Intervalo medio: 79.5 min
- Distribución: {'LONG': 12}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 2 |
| 03:00 | 3 |
| 12:00 | 1 |
| 22:00 | 1 |
| 23:00 | 3 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 12 | 16.67% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 0.9944777108157085 |
| median_final | 0.9942464941783926 |
| p5_final | 0.9864279740325176 |
| p95_final | 1.0030711933116447 |
| mean_max_dd | 0.007845732501473825 |
| p95_max_dd | 0.012605309269361804 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 39 < 100
- ❌ Test insuficiente: 17 < 40
- ❌ OPHELIA WR test 50.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-08 03:30:00 | ETH/USDT | STANDARD | 0.511 | LONG | 0.000% | -0.172% | 5m | ❌ |
| 2026-12-08 03:20:00 | ETC/USDT | STANDARD | 0.541 | LONG | 0.250% | -0.104% | 15m | ❌ |
| 2026-12-08 03:00:00 | WIF/USDT | OPHELIA | 0.766 | LONG | 0.403% | 0.000% | 5m | ✅ |
| 2026-12-08 02:50:00 | AAVE/USDT | STANDARD | 0.505 | LONG | 0.000% | -0.484% | 5m | ❌ |
| 2026-12-08 01:30:00 | DOGE/USDT | OPHELIA | 0.810 | LONG | 0.000% | -0.103% | 5m | ❌ |
| 2026-12-08 00:50:00 | AAVE/USDT | STANDARD | 0.531 | LONG | 0.174% | -0.186% | 20m | ❌ |
| 2026-12-08 00:45:00 | SOL/USDT | STANDARD | 0.527 | LONG | 0.017% | -0.319% | 5m | ❌ |
| 2026-12-07 23:45:00 | DOT/USDT | OPHELIA | 0.614 | LONG | 0.057% | -0.170% | 5m | ❌ |
| 2026-12-07 23:30:00 | ARB/USDT | STANDARD | 0.531 | LONG | 0.000% | -0.480% | 5m | ❌ |
| 2026-12-07 23:10:00 | XRP/USDT | STANDARD | 0.478 | LONG | 0.177% | -0.152% | 5m | ❌ |
| 2026-12-07 22:40:00 | VET/USDT | OPHELIA | 0.710 | LONG | 0.693% | -0.025% | 50m | ✅ |
| 2026-12-07 12:55:00 | VET/USDT | STANDARD | 0.538 | LONG | 0.000% | -0.443% | 20m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.