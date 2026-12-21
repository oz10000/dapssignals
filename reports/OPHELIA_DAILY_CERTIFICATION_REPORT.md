# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-21T14:27:01.069160+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.7273** (≥0.55 = predictor útil)
- Base rate test: 0.2667
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 0.00% | 0.00% | 0.00 | 0.00 |
| **STANDARD** | 0.520 | 20.00% | 66.67% | 5.00 | 3.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | VET/USDT | 0.866 | OPHELIA | 23:55 | CONTINUACIÓN | ✅ |
| 2 | APT/USDT | 0.792 | OPHELIA | 20:10 | CONTINUACIÓN | ❌ |
| 3 | APT/USDT | 0.669 | OPHELIA | 01:55 | CONTINUACIÓN | ❌ |
| 4 | ALGO/USDT | 0.641 | OPHELIA | 00:25 | CONTINUACIÓN | ❌ |
| 5 | SEI/USDT | 0.549 | STANDARD | 03:00 | CONTINUACIÓN | ❌ |
| 6 | PEPE/USDT | 0.536 | STANDARD | 22:30 | CONTINUACIÓN | ❌ |
| 7 | ARB/USDT | 0.535 | STANDARD | 01:35 | CONTINUACIÓN | ❌ |
| 8 | BTC/USDT | 0.521 | STANDARD | 03:25 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.4202%

## 6. Modelo Temporal

- Trades/día promedio: 4.0
- Intervalo medio: 62.1 min
- Distribución: {'LONG': 8}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 1 |
| 01:00 | 2 |
| 03:00 | 2 |
| 20:00 | 1 |
| 22:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 8 | 25.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 0.9992216630090488 |
| median_final | 0.9986671700767555 |
| p5_final | 0.9878200476956206 |
| p95_final | 1.0123576520180195 |
| mean_max_dd | 0.006260096158315843 |
| p95_max_dd | 0.01124186279447963 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 35 < 100
- ❌ Test insuficiente: 15 < 40
- ❌ OPHELIA WR test 0.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-21 03:25:00 | BTC/USDT | STANDARD | 0.521 | LONG | 0.296% | -0.000% | 5m | ✅ |
| 2026-12-21 03:00:00 | SEI/USDT | STANDARD | 0.549 | LONG | 0.000% | -0.294% | 5m | ❌ |
| 2026-12-21 01:55:00 | APT/USDT | OPHELIA | 0.669 | LONG | 0.307% | -0.195% | 10m | ❌ |
| 2026-12-21 01:35:00 | ARB/USDT | STANDARD | 0.535 | LONG | 0.182% | -0.201% | 10m | ❌ |
| 2026-12-21 00:25:00 | ALGO/USDT | OPHELIA | 0.641 | LONG | 0.203% | -0.481% | 10m | ❌ |
| 2026-12-20 23:55:00 | VET/USDT | OPHELIA | 0.866 | LONG | 1.150% | -0.130% | 25m | ✅ |
| 2026-12-20 22:30:00 | PEPE/USDT | STANDARD | 0.536 | LONG | 0.099% | -0.199% | 10m | ❌ |
| 2026-12-20 20:10:00 | APT/USDT | OPHELIA | 0.792 | LONG | 0.000% | -0.307% | 5m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.