# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-18T12:06:51.887201+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.5538** (≥0.55 = predictor útil)
- Base rate test: 0.2778
- ✅ **HIPÓTESIS VALIDADA**: El OPHELIA Score es un predictor superior al azar

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 0.00% | 0.00% | 0.00 | 0.00 |
| **STANDARD** | 0.450 | 0.00% | 0.00% | 0.00 | 0.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | VET/USDT | 0.950 | OPHELIA | 00:55 | CONTINUACIÓN | ✅ |
| 2 | VET/USDT | 0.945 | OPHELIA | 23:50 | CONTINUACIÓN | ✅ |
| 3 | LDO/USDT | 0.641 | OPHELIA | 21:30 | CONTINUACIÓN | ❌ |
| 4 | PEPE/USDT | 0.497 | STANDARD | 16:35 | CONTINUACIÓN | ❌ |
| 5 | WIF/USDT | 0.496 | STANDARD | 16:30 | CONTINUACIÓN | ❌ |
| 6 | APT/USDT | 0.492 | STANDARD | 21:15 | CONTINUACIÓN | ❌ |
| 7 | LINK/USDT | 0.483 | STANDARD | 22:25 | CONTINUACIÓN | ❌ |
| 8 | ALGO/USDT | 0.461 | STANDARD | 16:45 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.5041%

## 6. Modelo Temporal

- Trades/día promedio: 4.0
- Intervalo medio: 193.6 min
- Distribución: {'LONG': 8}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 00:00 | 1 |
| 16:00 | 3 |
| 21:00 | 2 |
| 22:00 | 1 |
| 23:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 8 | 37.50% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 0.9995080719959664 |
| median_final | 0.9987708703739153 |
| p5_final | 0.9869336471634785 |
| p95_final | 1.015158125813886 |
| mean_max_dd | 0.006789245803735736 |
| p95_max_dd | 0.012492576140933567 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 42 < 100
- ❌ Test insuficiente: 18 < 40
- ❌ OPHELIA WR test 0.0% < 55%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-17 22:25:00 | LINK/USDT | STANDARD | 0.483 | LONG | 0.250% | -0.184% | 30m | ❌ |
| 2026-12-17 21:30:00 | LDO/USDT | OPHELIA | 0.641 | LONG | 0.530% | -0.386% | 40m | ❌ |
| 2026-12-17 21:15:00 | APT/USDT | STANDARD | 0.492 | LONG | 0.688% | -0.258% | 120m | ❌ |
| 2026-12-17 16:45:00 | ALGO/USDT | STANDARD | 0.461 | LONG | 0.814% | -0.182% | 30m | ✅ |
| 2026-12-17 16:35:00 | PEPE/USDT | STANDARD | 0.497 | LONG | 0.000% | -0.495% | 5m | ❌ |
| 2026-12-17 16:30:00 | WIF/USDT | STANDARD | 0.496 | LONG | 0.000% | -0.509% | 5m | ❌ |
| 2026-12-17 00:55:00 | VET/USDT | OPHELIA | 0.950 | LONG | 0.314% | 0.000% | 35m | ✅ |
| 2026-12-16 23:50:00 | VET/USDT | OPHELIA | 0.945 | LONG | 0.210% | 0.000% | 20m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.