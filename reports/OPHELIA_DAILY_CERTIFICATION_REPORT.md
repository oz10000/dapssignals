# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-03T06:26:00.161666+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.8000** (≥0.55 = predictor útil)
- Base rate test: 0.1071
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 0.00% | 50.00% | 1.00 | 2.00 |
| **STANDARD** | 0.450 | 40.00% | 28.57% | 2.50 | 3.50 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | PEPE/USDT | 0.609 | OPHELIA | 23:45 | CONTINUACIÓN | ❌ |
| 2 | ADA/USDT | 0.598 | OPHELIA | 17:45 | CONTINUACIÓN | ❌ |
| 3 | AAVE/USDT | 0.597 | OPHELIA | 01:00 | CONTINUACIÓN | ❌ |
| 4 | NEAR/USDT | 0.558 | OPHELIA | 00:20 | CONTINUACIÓN | ✅ |
| 5 | APT/USDT | 0.548 | STANDARD | 22:00 | CONTINUACIÓN | ❌ |
| 6 | NEAR/USDT | 0.544 | STANDARD | 17:00 | CONTINUACIÓN | ❌ |
| 7 | INJ/USDT | 0.543 | STANDARD | 11:50 | CONTINUACIÓN | ❌ |
| 8 | AAVE/USDT | 0.543 | STANDARD | 11:55 | CONTINUACIÓN | ❌ |
| 9 | ARB/USDT | 0.539 | STANDARD | 21:30 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.3892%

## 6. Modelo Temporal

- Trades/día promedio: 4.5
- Intervalo medio: 98.8 min
- Distribución: {'LONG': 9}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 11:00 | 2 |
| 17:00 | 2 |
| 21:00 | 1 |
| 22:00 | 1 |
| 23:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 9 | 22.22% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0037844139250665 |
| median_final | 1.0035910890584308 |
| p5_final | 0.9892286985400469 |
| p95_final | 1.0194704306274174 |
| mean_max_dd | 0.005669566954548272 |
| p95_max_dd | 0.009859436731710308 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 63 < 100
- ❌ Test insuficiente: 28 < 40
- ❌ OPHELIA WR test 50.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-03 01:00:00 | AAVE/USDT | OPHELIA | 0.597 | LONG | 0.156% | -0.177% | 10m | ❌ |
| 2026-12-03 00:20:00 | NEAR/USDT | OPHELIA | 0.558 | LONG | 0.594% | 0.000% | 5m | ✅ |
| 2026-12-02 23:45:00 | PEPE/USDT | OPHELIA | 0.609 | LONG | 0.115% | -0.118% | 5m | ❌ |
| 2026-12-02 22:00:00 | APT/USDT | STANDARD | 0.548 | LONG | 0.000% | -0.421% | 5m | ❌ |
| 2026-12-02 21:30:00 | ARB/USDT | STANDARD | 0.539 | LONG | 0.682% | -0.051% | 25m | ✅ |
| 2026-12-02 17:45:00 | ADA/USDT | OPHELIA | 0.598 | LONG | 0.135% | -0.338% | 10m | ❌ |
| 2026-12-02 17:00:00 | NEAR/USDT | STANDARD | 0.544 | LONG | 0.319% | -0.255% | 5m | ❌ |
| 2026-12-02 11:55:00 | AAVE/USDT | STANDARD | 0.543 | LONG | 0.020% | -0.307% | 5m | ❌ |
| 2026-12-02 11:50:00 | INJ/USDT | STANDARD | 0.543 | LONG | 0.422% | -0.341% | 5m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.