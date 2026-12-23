# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-23T13:15:13.642352+00:00 UTC
**Estado:** ✅ CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.6926** (≥0.55 = predictor útil)
- Base rate test: 0.2979
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.600 | 40.00% | 100.00% | 0.16 | 1.00 |
| **STANDARD** | 0.600 | 62.50% | 80.00% | 0.25 | 2.50 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | BTC/USDT | 0.735 | OPHELIA | 18:35 | CONTINUACIÓN | ✅ |
| 2 | NEAR/USDT | 0.717 | OPHELIA | 17:35 | CONTINUACIÓN | ❌ |
| 3 | VET/USDT | 0.679 | OPHELIA | 21:00 | CONTINUACIÓN | ❌ |
| 4 | VET/USDT | 0.645 | OPHELIA | 22:25 | CONTINUACIÓN | ❌ |
| 5 | VET/USDT | 0.619 | OPHELIA | 21:25 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.6670%

## 6. Modelo Temporal

- Trades/día promedio: 1.67
- Intervalo medio: 2123.8 min
- Distribución: {'LONG': 5}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 17:00 | 1 |
| 18:00 | 1 |
| 21:00 | 2 |
| 22:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 5 | 40.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0089138411881093 |
| median_final | 1.008964255950355 |
| p5_final | 0.9899792762436935 |
| p95_final | 1.0304883642385112 |
| mean_max_dd | 0.005148136326827687 |
| p95_max_dd | 0.011359333033451336 |
| ruin_prob | 0.0 |

## 10. Certificación

✅ Todos los criterios aprobados

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-22 18:35:00 | BTC/USDT | OPHELIA | 0.735 | LONG | 1.032% | -0.105% | 15m | ✅ |
| 2026-12-22 17:35:00 | NEAR/USDT | OPHELIA | 0.717 | LONG | 0.963% | -0.459% | 10m | ❌ |
| 2026-12-19 22:25:00 | VET/USDT | OPHELIA | 0.645 | LONG | 0.402% | -0.719% | 5m | ❌ |
| 2026-12-19 21:25:00 | VET/USDT | OPHELIA | 0.619 | LONG | 1.631% | 0.000% | 5m | ✅ |
| 2026-12-16 21:00:00 | VET/USDT | OPHELIA | 0.679 | LONG | 0.000% | -0.238% | 15m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.