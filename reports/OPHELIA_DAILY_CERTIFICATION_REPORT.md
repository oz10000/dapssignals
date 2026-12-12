# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-12T21:42:36.860751+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.7727** (≥0.55 = predictor útil)
- Base rate test: 0.3529
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 0.00% | 50.00% | 1.50 | 2.00 |
| **STANDARD** | 0.450 | 33.33% | 80.00% | 3.00 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | WIF/USDT | 0.923 | OPHELIA | 11:15 | CONTINUACIÓN | ✅ |
| 2 | AAVE/USDT | 0.845 | OPHELIA | 07:20 | CONTINUACIÓN | ❌ |
| 3 | VET/USDT | 0.552 | OPHELIA | 10:15 | CONTINUACIÓN | ❌ |
| 4 | APT/USDT | 0.533 | STANDARD | 09:10 | CONTINUACIÓN | ❌ |
| 5 | ETC/USDT | 0.527 | STANDARD | 03:40 | CONTINUACIÓN | ❌ |
| 6 | UNI/USDT | 0.522 | STANDARD | 08:05 | CONTINUACIÓN | ❌ |
| 7 | ETH/USDT | 0.512 | STANDARD | 03:50 | CONTINUACIÓN | ❌ |
| 8 | SEI/USDT | 0.501 | STANDARD | 08:15 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.2321%

## 6. Modelo Temporal

- Trades/día promedio: 4.0
- Intervalo medio: 214.3 min
- Distribución: {'LONG': 8}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 03:00 | 2 |
| 07:00 | 1 |
| 08:00 | 2 |
| 09:00 | 1 |
| 10:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 8 | 12.50% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 0.9978058555562833 |
| median_final | 0.9977081491086788 |
| p5_final | 0.9951258009674849 |
| p95_final | 1.0022526097488162 |
| mean_max_dd | 0.002980699869659838 |
| p95_max_dd | 0.004319374017001023 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 38 < 100
- ❌ Test insuficiente: 17 < 40
- ❌ OPHELIA WR test 50.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-12 11:15:00 | WIF/USDT | OPHELIA | 0.923 | LONG | 0.177% | 0.000% | 5m | ✅ |
| 2026-12-12 09:10:00 | APT/USDT | STANDARD | 0.533 | LONG | 0.060% | -0.060% | 10m | ❌ |
| 2026-12-12 08:15:00 | SEI/USDT | STANDARD | 0.501 | LONG | 0.000% | -0.171% | 20m | ❌ |
| 2026-12-12 08:05:00 | UNI/USDT | STANDARD | 0.522 | LONG | 0.000% | -0.079% | 5m | ❌ |
| 2026-12-12 07:20:00 | AAVE/USDT | OPHELIA | 0.845 | LONG | 0.091% | -0.091% | 5m | ❌ |
| 2026-12-12 03:50:00 | ETH/USDT | STANDARD | 0.512 | LONG | 0.000% | -0.115% | 5m | ❌ |
| 2026-12-12 03:40:00 | ETC/USDT | STANDARD | 0.527 | LONG | 0.130% | -0.195% | 5m | ❌ |
| 2026-12-11 10:15:00 | VET/USDT | OPHELIA | 0.552 | LONG | 0.000% | -0.252% | 15m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.