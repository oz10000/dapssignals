# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-13T21:00:21.636994+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.4444** (≥0.55 = predictor útil)
- Base rate test: 0.3333
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 33.33% | 0.00% | 1.50 | 2.00 |
| **STANDARD** | 0.450 | 57.14% | 20.00% | 3.50 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | AVAX/USDT | 0.877 | OPHELIA | 01:45 | CONTINUACIÓN | ❌ |
| 2 | LINK/USDT | 0.860 | OPHELIA | 04:55 | CONTINUACIÓN | ❌ |
| 3 | VET/USDT | 0.654 | OPHELIA | 09:40 | CONTINUACIÓN | ❌ |
| 4 | ARB/USDT | 0.549 | STANDARD | 02:05 | CONTINUACIÓN | ✅ |
| 5 | VET/USDT | 0.544 | STANDARD | 11:15 | CONTINUACIÓN | ❌ |
| 6 | APT/USDT | 0.542 | STANDARD | 03:35 | CONTINUACIÓN | ✅ |
| 7 | ARB/USDT | 0.529 | STANDARD | 07:15 | CONTINUACIÓN | ❌ |
| 8 | DOGE/USDT | 0.526 | STANDARD | 02:35 | CONTINUACIÓN | ❌ |
| 9 | ETC/USDT | 0.484 | STANDARD | 02:35 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.3115%

## 6. Modelo Temporal

- Trades/día promedio: 4.5
- Intervalo medio: 185.0 min
- Distribución: {'LONG': 9}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 01:00 | 1 |
| 02:00 | 3 |
| 03:00 | 1 |
| 09:00 | 1 |
| 11:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 9 | 33.33% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0089591764834533 |
| median_final | 1.008489899592905 |
| p5_final | 0.9969623082574344 |
| p95_final | 1.0227534394668414 |
| mean_max_dd | 0.002865461701855568 |
| p95_max_dd | 0.00575840257622891 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 40 < 100
- ❌ Test insuficiente: 18 < 40
- ❌ AUC test bajo: 0.444 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 33.3%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-13 07:15:00 | ARB/USDT | STANDARD | 0.529 | LONG | 0.000% | -0.437% | 5m | ❌ |
| 2026-12-13 04:55:00 | LINK/USDT | OPHELIA | 0.860 | LONG | 0.027% | -0.124% | 5m | ❌ |
| 2026-12-13 03:35:00 | APT/USDT | STANDARD | 0.542 | LONG | 0.292% | -0.088% | 50m | ✅ |
| 2026-12-13 02:35:00 | DOGE/USDT | STANDARD | 0.526 | LONG | 0.144% | -0.103% | 25m | ❌ |
| 2026-12-13 02:35:00 | ETC/USDT | STANDARD | 0.484 | LONG | 0.844% | -0.103% | 10m | ✅ |
| 2026-12-13 02:05:00 | ARB/USDT | STANDARD | 0.549 | LONG | 0.818% | -0.080% | 10m | ✅ |
| 2026-12-13 01:45:00 | AVAX/USDT | OPHELIA | 0.877 | LONG | 0.103% | -0.121% | 10m | ❌ |
| 2026-12-12 11:15:00 | VET/USDT | STANDARD | 0.544 | LONG | 0.000% | -0.076% | 5m | ❌ |
| 2026-12-12 09:40:00 | VET/USDT | OPHELIA | 0.654 | LONG | 0.026% | -0.102% | 5m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.