# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-11-22T14:11:28.188355+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.4167** (≥0.55 = predictor útil)
- Base rate test: 0.5714
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 0.00% | 0.00% | 0.00 | 0.00 |
| **STANDARD** | 0.450 | 40.00% | 100.00% | 5.00 | 2.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | LDO/USDT | 0.782 | OPHELIA | 21:15 | CONTINUACIÓN | ❌ |
| 2 | ARB/USDT | 0.739 | OPHELIA | 22:40 | CONTINUACIÓN | ✅ |
| 3 | SUI/USDT | 0.715 | OPHELIA | 03:50 | CONTINUACIÓN | ❌ |
| 4 | SOL/USDT | 0.673 | OPHELIA | 05:15 | CONTINUACIÓN | ✅ |
| 5 | VET/USDT | 0.547 | STANDARD | 04:50 | CONTINUACIÓN | ❌ |
| 6 | WIF/USDT | 0.543 | STANDARD | 22:50 | CONTINUACIÓN | ❌ |
| 7 | SEI/USDT | 0.538 | STANDARD | 05:15 | CONTINUACIÓN | ✅ |
| 8 | ETC/USDT | 0.523 | STANDARD | 03:00 | CONTINUACIÓN | ❌ |
| 9 | APT/USDT | 0.506 | STANDARD | 20:25 | CONTINUACIÓN | ✅ |
| 10 | ADA/USDT | 0.502 | STANDARD | 05:15 | CONTINUACIÓN | ✅ |
| 11 | PEPE/USDT | 0.473 | STANDARD | 22:45 | CONTINUACIÓN | ❌ |
| 12 | UNI/USDT | 0.455 | STANDARD | 05:15 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.4180%

## 6. Modelo Temporal

- Trades/día promedio: 6.0
- Intervalo medio: 66.2 min
- Distribución: {'LONG': 12}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 03:00 | 2 |
| 05:00 | 4 |
| 20:00 | 1 |
| 21:00 | 1 |
| 22:00 | 3 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 12 | 50.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.012197968560975 |
| median_final | 1.0120818829919074 |
| p5_final | 1.0013893653346606 |
| p95_final | 1.023119493102785 |
| mean_max_dd | 0.0024147926590846786 |
| p95_max_dd | 0.0047530005734575135 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 46 < 100
- ❌ Test insuficiente: 21 < 40
- ❌ AUC test bajo: 0.417 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-11-22 05:15:00 | SOL/USDT | OPHELIA | 0.673 | LONG | 0.876% | -0.101% | 5m | ✅ |
| 2026-11-22 05:15:00 | SEI/USDT | STANDARD | 0.538 | LONG | 0.705% | 0.000% | 5m | ✅ |
| 2026-11-22 05:15:00 | ADA/USDT | STANDARD | 0.502 | LONG | 0.769% | 0.000% | 5m | ✅ |
| 2026-11-22 05:15:00 | UNI/USDT | STANDARD | 0.455 | LONG | 0.905% | -0.043% | 5m | ✅ |
| 2026-11-22 04:50:00 | VET/USDT | STANDARD | 0.547 | LONG | 0.000% | -0.354% | 10m | ❌ |
| 2026-11-22 03:50:00 | SUI/USDT | OPHELIA | 0.715 | LONG | 0.109% | -0.375% | 10m | ❌ |
| 2026-11-22 03:00:00 | ETC/USDT | STANDARD | 0.523 | LONG | 0.000% | -0.147% | 10m | ❌ |
| 2026-11-21 22:50:00 | WIF/USDT | STANDARD | 0.543 | LONG | 0.000% | -0.254% | 5m | ❌ |
| 2026-11-21 22:45:00 | PEPE/USDT | STANDARD | 0.473 | LONG | 0.000% | -0.230% | 5m | ❌ |
| 2026-11-21 22:40:00 | ARB/USDT | OPHELIA | 0.739 | LONG | 0.290% | -0.070% | 5m | ✅ |
| 2026-11-21 21:15:00 | LDO/USDT | OPHELIA | 0.782 | LONG | 0.000% | -0.471% | 25m | ❌ |
| 2026-11-21 20:25:00 | APT/USDT | STANDARD | 0.506 | LONG | 0.324% | -0.027% | 15m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.