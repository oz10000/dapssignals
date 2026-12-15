# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-15T00:46:17.332319+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **nan** (≥0.55 = predictor útil)
- Base rate test: 0.0000
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 50.00% | 0.00% | 2.00 | 2.00 |
| **STANDARD** | 0.450 | 57.14% | 0.00% | 3.50 | 4.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | LDO/USDT | 0.827 | OPHELIA | 08:00 | CONTINUACIÓN | ✅ |
| 2 | VET/USDT | 0.789 | OPHELIA | 21:15 | CONTINUACIÓN | ✅ |
| 3 | PEPE/USDT | 0.727 | OPHELIA | 06:30 | CONTINUACIÓN | ❌ |
| 4 | VET/USDT | 0.582 | OPHELIA | 22:30 | CONTINUACIÓN | ❌ |
| 5 | LTC/USDT | 0.548 | STANDARD | 11:05 | CONTINUACIÓN | ❌ |
| 6 | AVAX/USDT | 0.535 | STANDARD | 10:50 | CONTINUACIÓN | ❌ |
| 7 | DOT/USDT | 0.527 | STANDARD | 06:55 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.2099%

## 6. Modelo Temporal

- Trades/día promedio: 3.5
- Intervalo medio: 138.3 min
- Distribución: {'LONG': 7}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 06:00 | 2 |
| 08:00 | 1 |
| 10:00 | 1 |
| 21:00 | 1 |
| 22:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 7 | 28.57% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 0.999403387106043 |
| median_final | 0.9991102254490674 |
| p5_final | 0.9925191082607683 |
| p95_final | 1.007242720310089 |
| mean_max_dd | 0.0036917977147452063 |
| p95_max_dd | 0.006872073694309916 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 26 < 100
- ❌ Test insuficiente: 12 < 40
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 50.0%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-14 11:05:00 | LTC/USDT | STANDARD | 0.548 | LONG | 0.400% | -0.200% | 10m | ❌ |
| 2026-12-14 10:50:00 | AVAX/USDT | STANDARD | 0.535 | LONG | 0.000% | -0.122% | 5m | ❌ |
| 2026-12-14 08:00:00 | LDO/USDT | OPHELIA | 0.827 | LONG | 0.635% | -0.053% | 5m | ✅ |
| 2026-12-14 06:55:00 | DOT/USDT | STANDARD | 0.527 | LONG | 0.231% | -0.124% | 5m | ❌ |
| 2026-12-14 06:30:00 | PEPE/USDT | OPHELIA | 0.727 | LONG | 0.107% | -0.214% | 5m | ❌ |
| 2026-12-13 22:30:00 | VET/USDT | OPHELIA | 0.582 | LONG | 0.000% | -0.151% | 5m | ❌ |
| 2026-12-13 21:15:00 | VET/USDT | OPHELIA | 0.789 | LONG | 0.227% | 0.000% | 10m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.