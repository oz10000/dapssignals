# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-16T16:47:39.084427+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.5577** (≥0.55 = predictor útil)
- Base rate test: 0.2353
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 50.00% | 50.00% | 2.00 | 2.00 |
| **STANDARD** | 0.550 | 28.57% | 50.00% | 3.50 | 2.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | CRV/USDT | 0.576 | OPHELIA | 23:50 | CONTINUACIÓN | ✅ |
| 2 | LDO/USDT | 0.566 | OPHELIA | 00:00 | CONTINUACIÓN | ❌ |
| 3 | WIF/USDT | 0.561 | OPHELIA | 22:40 | CONTINUACIÓN | ✅ |
| 4 | LINK/USDT | 0.556 | OPHELIA | 04:40 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.2095%

## 6. Modelo Temporal

- Trades/día promedio: 2.0
- Intervalo medio: 120.0 min
- Distribución: {'LONG': 4}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 1 |
| 04:00 | 1 |
| 22:00 | 1 |
| 23:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 4 | 50.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.008641005536776 |
| median_final | 1.0085781224912886 |
| p5_final | 0.9962759149249842 |
| p95_final | 1.0201171539541227 |
| mean_max_dd | 0.0013705735072234953 |
| p95_max_dd | 0.003114121704674674 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 37 < 100
- ❌ Test insuficiente: 17 < 40
- ❌ OPHELIA WR test 50.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-16 04:40:00 | LINK/USDT | OPHELIA | 0.556 | LONG | 0.100% | -0.185% | 5m | ❌ |
| 2026-12-16 00:00:00 | LDO/USDT | OPHELIA | 0.566 | LONG | 0.000% | -0.214% | 10m | ❌ |
| 2026-12-15 23:50:00 | CRV/USDT | OPHELIA | 0.576 | LONG | 0.560% | -0.080% | 10m | ✅ |
| 2026-12-15 22:40:00 | WIF/USDT | OPHELIA | 0.561 | LONG | 0.696% | -0.099% | 10m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.