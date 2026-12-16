# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-16T01:59:32.042944+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.7333** (≥0.55 = predictor útil)
- Base rate test: 0.2941
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 50.00% | 100.00% | 2.00 | 2.00 |
| **STANDARD** | 0.450 | 80.00% | 40.00% | 5.00 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | APT/USDT | 0.881 | OPHELIA | 08:35 | CONTINUACIÓN | ✅ |
| 2 | PEPE/USDT | 0.880 | OPHELIA | 08:45 | CONTINUACIÓN | ✅ |
| 3 | LINK/USDT | 0.545 | STANDARD | 07:40 | CONTINUACIÓN | ✅ |
| 4 | LTC/USDT | 0.544 | STANDARD | 11:00 | CONTINUACIÓN | ❌ |
| 5 | NEAR/USDT | 0.543 | STANDARD | 08:10 | CONTINUACIÓN | ❌ |
| 6 | AAVE/USDT | 0.535 | STANDARD | 09:20 | CONTINUACIÓN | ❌ |
| 7 | AVAX/USDT | 0.528 | STANDARD | 07:50 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.4806%

## 6. Modelo Temporal

- Trades/día promedio: 7.0
- Intervalo medio: 33.3 min
- Distribución: {'LONG': 7}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 07:00 | 2 |
| 08:00 | 3 |
| 09:00 | 1 |
| 11:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 7 | 42.86% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.003868685144964 |
| median_final | 1.0038537469244257 |
| p5_final | 0.9934289064812414 |
| p95_final | 1.0148112616297917 |
| mean_max_dd | 0.003988886909585538 |
| p95_max_dd | 0.008093636220441796 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 39 < 100
- ❌ Test insuficiente: 17 < 40

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-15 11:00:00 | LTC/USDT | STANDARD | 0.544 | LONG | 0.126% | -0.579% | 5m | ❌ |
| 2026-12-15 09:20:00 | AAVE/USDT | STANDARD | 0.535 | LONG | 0.480% | -0.251% | 5m | ❌ |
| 2026-12-15 08:45:00 | PEPE/USDT | OPHELIA | 0.880 | LONG | 1.057% | -0.089% | 15m | ✅ |
| 2026-12-15 08:35:00 | APT/USDT | OPHELIA | 0.881 | LONG | 0.279% | 0.000% | 10m | ✅ |
| 2026-12-15 08:10:00 | NEAR/USDT | STANDARD | 0.543 | LONG | 0.087% | -0.217% | 5m | ❌ |
| 2026-12-15 07:50:00 | AVAX/USDT | STANDARD | 0.528 | LONG | 0.018% | -0.163% | 5m | ❌ |
| 2026-12-15 07:40:00 | LINK/USDT | STANDARD | 0.545 | LONG | 0.550% | -0.101% | 20m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.