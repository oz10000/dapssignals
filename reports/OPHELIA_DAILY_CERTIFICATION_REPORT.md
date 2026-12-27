# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-27T12:47:00.687904+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.3824** (≥0.55 = predictor útil)
- Base rate test: 0.2609
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 75.00% | 0.00% | 2.00 | 2.00 |
| **STANDARD** | 0.450 | 40.00% | 0.00% | 5.00 | 3.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | LDO/USDT | 0.854 | OPHELIA | 03:30 | CONTINUACIÓN | ✅ |
| 2 | UNI/USDT | 0.804 | OPHELIA | 02:45 | CONTINUACIÓN | ✅ |
| 3 | VET/USDT | 0.799 | OPHELIA | 10:10 | CONTINUACIÓN | ✅ |
| 4 | SUI/USDT | 0.788 | OPHELIA | 19:05 | CONTINUACIÓN | ❌ |
| 5 | PEPE/USDT | 0.543 | STANDARD | 21:15 | CONTINUACIÓN | ❌ |
| 6 | SEI/USDT | 0.517 | STANDARD | 01:40 | CONTINUACIÓN | ❌ |
| 7 | APT/USDT | 0.503 | STANDARD | 19:00 | CONTINUACIÓN | ✅ |
| 8 | SEI/USDT | 0.497 | STANDARD | 19:00 | CONTINUACIÓN | ❌ |
| 9 | UNI/USDT | 0.489 | STANDARD | 20:10 | CONTINUACIÓN | ✅ |
| 10 | VET/USDT | 0.475 | STANDARD | 04:05 | CONTINUACIÓN | ❌ |
| 11 | SOL/USDT | 0.463 | STANDARD | 01:05 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.2376%

## 6. Modelo Temporal

- Trades/día promedio: 5.5
- Intervalo medio: 119.4 min
- Distribución: {'LONG': 11}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 01:00 | 2 |
| 10:00 | 1 |
| 19:00 | 3 |
| 20:00 | 1 |
| 21:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 11 | 45.45% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.007927393243504 |
| median_final | 1.0077837450695595 |
| p5_final | 0.9993917310126444 |
| p95_final | 1.0169545736255496 |
| mean_max_dd | 0.002061110889085812 |
| p95_max_dd | 0.0040988909090738995 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 52 < 100
- ❌ Test insuficiente: 23 < 40
- ❌ AUC test bajo: 0.382 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 75.0%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-27 04:05:00 | VET/USDT | STANDARD | 0.475 | LONG | 0.000% | -0.210% | 15m | ❌ |
| 2026-12-27 03:30:00 | LDO/USDT | OPHELIA | 0.854 | LONG | 0.645% | 0.000% | 30m | ✅ |
| 2026-12-27 02:45:00 | UNI/USDT | OPHELIA | 0.804 | LONG | 0.331% | -0.088% | 5m | ✅ |
| 2026-12-27 01:40:00 | SEI/USDT | STANDARD | 0.517 | LONG | 0.000% | -0.066% | 5m | ❌ |
| 2026-12-27 01:05:00 | SOL/USDT | STANDARD | 0.463 | LONG | 0.133% | -0.100% | 10m | ❌ |
| 2026-12-26 21:15:00 | PEPE/USDT | STANDARD | 0.543 | LONG | 0.145% | -0.088% | 10m | ❌ |
| 2026-12-26 20:10:00 | UNI/USDT | STANDARD | 0.489 | LONG | 0.706% | -0.088% | 25m | ✅ |
| 2026-12-26 19:05:00 | SUI/USDT | OPHELIA | 0.788 | LONG | 0.000% | -0.245% | 5m | ❌ |
| 2026-12-26 19:00:00 | APT/USDT | STANDARD | 0.503 | LONG | 0.290% | -0.029% | 10m | ✅ |
| 2026-12-26 19:00:00 | SEI/USDT | STANDARD | 0.497 | LONG | 0.000% | -0.230% | 15m | ❌ |
| 2026-12-26 10:10:00 | VET/USDT | OPHELIA | 0.799 | LONG | 0.294% | -0.068% | 65m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.