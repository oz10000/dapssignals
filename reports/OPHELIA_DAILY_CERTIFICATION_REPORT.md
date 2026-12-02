# 🌟 OPHELIA DAILY CERTIFICATION REPORT

**Generado:** 2026-12-02T01:25:40.805856+00:00 UTC
**Estado:** ❌ NO CERTIFICADO

---

## 1. Validación de Hipótesis

- AUC test: **0.4167** (≥0.55 = predictor útil)
- Base rate test: 0.2941
- ❌ **HIPÓTESIS RECHAZADA**: El OPHELIA Score no supera al azar en test

## 2. Thresholds Calibrados

| Nivel | Threshold | WR Train | WR Test | TPD Train | TPD Test |
|-------|-----------|----------|---------|-----------|----------|
| **OPHELIA** | 0.550 | 100.00% | 0.00% | 2.00 | 2.00 |
| **STANDARD** | 0.550 | 50.00% | 33.33% | 4.00 | 3.00 |

## 3. OPHELIA RANKING — LONG

| Rank | Activo | Score | Tier | Hora ARG | Tipo | Resultado |
|------|--------|-------|------|----------|------|-----------|
| 1 | WIF/USDT | 0.821 | OPHELIA | 08:05 | CONTINUACIÓN | ❌ |
| 2 | VET/USDT | 0.797 | OPHELIA | 22:10 | CONTINUACIÓN | ✅ |
| 3 | VET/USDT | 0.706 | OPHELIA | 23:10 | CONTINUACIÓN | ✅ |
| 4 | ALGO/USDT | 0.644 | OPHELIA | 06:00 | CONTINUACIÓN | ✅ |

## 4. OPHELIA RANKING — SHORT

_Sin señales SHORT en el período._

## 5. Leverage por Nivel

- OPHELIA: máx seguro **30x**, recomendado **21x**
- MAE p95 histórico: 0.4247%

## 6. Modelo Temporal

- Trades/día promedio: 2.0
- Intervalo medio: 198.3 min
- Distribución: {'LONG': 4}

### Horas más frecuentes (ARG)

| Hora | N trades |
|------|----------|
| 06:00 | 1 |
| 08:00 | 1 |
| 22:00 | 1 |
| 23:00 | 1 |

## 7. Clasificación de Movimientos

| Tipo | N | WR |
|------|---|-----|
| CONTINUACIÓN | 4 | 75.00% |

## 8. Walk-Forward

❌ Datos insuficientes

## 9. Monte Carlo (10,000 sims)

| Métrica | Valor |
|---------|-------|
| mean_final | 1.0047944746543456 |
| median_final | 1.004763660909159 |
| p5_final | 1.0015335025586234 |
| p95_final | 1.0078972249064009 |
| mean_max_dd | 0.0005170387929144035 |
| p95_max_dd | 0.0014978825818292851 |
| ruin_prob | 0.0 |

## 10. Certificación

### Razones de rechazo
- ❌ Train insuficiente: 37 < 100
- ❌ Test insuficiente: 17 < 40
- ❌ AUC test bajo: 0.417 < 0.55
- ❌ OPHELIA WR test 0.0% < 55%
- ❌ Degradación excesiva: 100.0%

## 11. Últimas 20 Señales (OPHELIA + STANDARD)

| Fecha ARG | Activo | Tier | Score | Dir | MFE | MAE | Dur | Win |
|-----------|--------|------|-------|-----|-----|-----|-----|-----|
| 2026-12-01 08:05:00 | WIF/USDT | OPHELIA | 0.821 | LONG | 0.000% | -0.500% | 5m | ❌ |
| 2026-12-01 06:00:00 | ALGO/USDT | OPHELIA | 0.644 | LONG | 0.259% | 0.000% | 5m | ✅ |
| 2026-11-30 23:10:00 | VET/USDT | OPHELIA | 0.706 | LONG | 0.362% | 0.000% | 5m | ✅ |
| 2026-11-30 22:10:00 | VET/USDT | OPHELIA | 0.797 | LONG | 0.257% | 0.000% | 30m | ✅ |

---

## Declaración de Honestidad

El OPHELIA Score es P(win|features) validado en out-of-sample.
**No se filtra por resultado posterior.**
**No se selecciona winners a posteriori.**
El WR reportado es el WR real de las señales seleccionadas por el score.