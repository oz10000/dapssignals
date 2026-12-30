# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-30T13:47:09.495519+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.2391** (≥0.55 = predictor útil)
- Base rate test: 0.0800
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 25.00% | 0.00% | 2.00 | 2.00 |
| **STANDARD** | 0.450 | 30.00% | 0.00% | 5.00 | 5.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | AVAX/USDT | 0.758 | OPHELIA | 02:15 | CONTINUACIÓN | ❌ |
| 2 | ARB/USDT | 0.756 | OPHELIA | 02:10 | CONTINUACIÓN | ✅ |
| 3 | ALGO/USDT | 0.691 | OPHELIA | 18:45 | CONTINUACIÓN | ❌ |
| 4 | VET/USDT | 0.643 | OPHELIA | 01:30 | CONTINUACIÓN | ❌ |
| 5 | BNB/USDT | 0.540 | STANDARD | 02:15 | CONTINUACIÓN | ❌ |
| 6 | NEAR/USDT | 0.528 | STANDARD | 21:20 | CONTINUACIÓN | ❌ |
| 7 | PEPE/USDT | 0.512 | STANDARD | 00:00 | CONTINUACIÓN | ❌ |
| 8 | UNI/USDT | 0.502 | STANDARD | 21:55 | CONTINUACIÓN | ❌ |
| 9 | LDO/USDT | 0.501 | STANDARD | 19:10 | CONTINUACIÓN | ✅ |
| 10 | APT/USDT | 0.493 | STANDARD | 18:10 | CONTINUACIÓN | ❌ |
| 11 | LDO/USDT | 0.489 | STANDARD | 18:10 | CONTINUACIÓN | ❌ |
| 12 | ADA/USDT | 0.460 | STANDARD | 01:45 | CONTINUACIÓN | ❌ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.5623%

## 6. Modelo Temporal

- Trades/día promedio: 6.0
- Intervalo medio: 165.0 min
- Distribución: {'LONG': 12}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 01:00 | 2 |
| 02:00 | 3 |
| 18:00 | 3 |
| 19:00 | 1 |
| 21:00 | 2 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 12 | 16.67% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 0.9950868818426403 |
| median_final | 0.994619104048229 |
| p5_final | 0.9860039013242051 |
| p95_final | 1.005591341097645 |
| mean_max_dd | 0.008003859258570861 |
| p95_max_dd | 0.013366092277514929 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 56 < 100
- ❌ Test insuficiente: 25 < 40
- ❌ AUC test bajo: 0.239 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 25.0%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-30 02:15:00 | AVAX/USDT | OPHELIA | 0.758 | LONG | 0.107% | -0.357% | 5m | ❌ |
| 2026-12-30 02:15:00 | BNB/USDT | STANDARD | 0.540 | LONG | 0.230% | -0.111% | 5m | ❌ |
| 2026-12-30 02:10:00 | ARB/USDT | OPHELIA | 0.756 | LONG | 0.846% | -0.031% | 5m | ✅ |
| 2026-12-30 01:45:00 | ADA/USDT | STANDARD | 0.460 | LONG | 0.000% | -0.163% | 5m | ❌ |
| 2026-12-30 00:00:00 | PEPE/USDT | STANDARD | 0.512 | LONG | 0.092% | -0.182% | 15m | ❌ |
| 2026-12-29 21:55:00 | UNI/USDT | STANDARD | 0.502 | LONG | 0.066% | -0.329% | 5m | ❌ |
| 2026-12-29 21:20:00 | NEAR/USDT | STANDARD | 0.528 | LONG | 0.000% | -0.813% | 5m | ❌ |
| 2026-12-29 19:10:00 | LDO/USDT | STANDARD | 0.501 | LONG | 0.364% | 0.000% | 10m | ✅ |
| 2026-12-29 18:45:00 | ALGO/USDT | OPHELIA | 0.691 | LONG | 0.385% | -0.245% | 10m | ❌ |
| 2026-12-29 18:10:00 | APT/USDT | STANDARD | 0.493 | LONG | 0.153% | -0.214% | 15m | ❌ |
| 2026-12-29 18:10:00 | LDO/USDT | STANDARD | 0.489 | LONG | 0.000% | -0.091% | 5m | ❌ |
| 2026-12-29 01:30:00 | VET/USDT | OPHELIA | 0.643 | LONG | 0.000% | -0.194% | 5m | ❌ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.