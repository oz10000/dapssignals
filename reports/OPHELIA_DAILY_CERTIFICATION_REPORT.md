# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-24T13:23:17.495695+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.5844** (≥0.55 = predictor útil)
- Base rate test: 0.2414
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 50.00% | 50.00% | 2.00 | 2.00 |
| **STANDARD** | 0.600 | 33.33% | 50.00% | 1.50 | 2.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | CRV/USDT | 0.701 | OPHELIA | 04:00 | CONTINUACIÓN | ❌ |
| 2 | VET/USDT | 0.636 | OPHELIA | 01:10 | CONTINUACIÓN | ❌ |
| 3 | LDO/USDT | 0.616 | OPHELIA | 18:55 | CONTINUACIÓN | ✅ |
| 4 | LDO/USDT | 0.605 | OPHELIA | 17:45 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.3389%

## 6. Modelo Temporal

- Trades/día promedio: 2.0
- Intervalo medio: 205.0 min
- Distribución: {'LONG': 4}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 01:00 | 1 |
| 04:00 | 1 |
| 17:00 | 1 |
| 18:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 4 | 25.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0020564859362788 |
| median_final | 1.0019910518804764 |
| p5_final | 0.9940720141159495 |
| p95_final | 1.0140066401344043 |
| mean_max_dd | 0.0024675612376330886 |
| p95_max_dd | 0.00533383718616891 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 65 < 100
- ❌ Test insuficiente: 29 < 40
- ❌ OPHELIA WR test 50.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-24 04:00:00 | CRV/USDT | OPHELIA | 0.701 | LONG | 0.000% | -0.076% | 10m | ❌ |
| 2026-12-24 01:10:00 | VET/USDT | OPHELIA | 0.636 | LONG | 0.000% | -0.118% | 5m | ❌ |
| 2026-12-23 18:55:00 | LDO/USDT | OPHELIA | 0.616 | LONG | 0.894% | -0.094% | 10m | ✅ |
| 2026-12-23 17:45:00 | LDO/USDT | OPHELIA | 0.605 | LONG | 0.709% | -0.378% | 20m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.