# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2027-01-02T13:09:56.025238+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.5938** (≥0.55 = predictor útil)
- Base rate test: 0.3333
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 66.67% | 50.00% | 1.50 | 2.00 |
| **STANDARD** | 0.600 | 66.67% | 50.00% | 1.50 | 2.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | VET/USDT | 0.792 | OPHELIA | 03:25 | CONTINUACIÓN | ✅ |
| 2 | ALGO/USDT | 0.660 | OPHELIA | 07:40 | CONTINUACIÓN | ✅ |
| 3 | DOGE/USDT | 0.652 | OPHELIA | 06:00 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.1007%

## 6. Modelo Temporal

- Trades/día promedio: 1.5
- Intervalo medio: 847.5 min
- Distribución: {'LONG': 3}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 03:00 | 1 |
| 06:00 | 1 |
| 07:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 3 | 100.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.009419418719145 |
| median_final | 1.009424903743993 |
| p5_final | 1.0067071219248571 |
| p95_final | 1.0121500226901399 |
| mean_max_dd | 0.0 |
| p95_max_dd | 0.0 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 25 < 100
- ❌ Test insuficiente: 12 < 40
- ❌ OPHELIA WR test 50.0% < 55%
- ❌ Degradación excesiva: 16.7%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2027-01-02 07:40:00 | ALGO/USDT | OPHELIA | 0.660 | LONG | 0.749% | -0.104% | 20m | ✅ |
| 2027-01-02 06:00:00 | DOGE/USDT | OPHELIA | 0.652 | LONG | 0.296% | -0.068% | 20m | ✅ |
| 2027-01-01 03:25:00 | VET/USDT | OPHELIA | 0.792 | LONG | 0.310% | 0.000% | 15m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.