# 📐 ESTRATEGIA DE TRADING
## CRT + Turtle Soup — Enfoque Vela 3

---

## NOMBRE DE LA ESTRATEGIA
**CRT Vela 3 + Key Level + SMT**

## TIPO
Reversal / Trend-Following (operando la distribución)

## MARCOS TEMPORALES
| Rol | Timeframe |
|-----|-----------|
| **Contexto** | Semanal |
| **Bias** | Diario |
| **Operación** | 4 Horas |
| **Entrada** | 1 Hora / 15 Minutos |

## ACTIVOS
| Activo | Par SMT | Tipo |
|--------|---------|------|
| EUR/USD | DXY + GBP/USD | Inverso |
| GBP/USD | DXY + EUR/USD | Inverso |
| BTC/USD | ETH/USD | Directo |
| XAU/USD | XAG/USD | Directo |
| ES (S&P) | NQ + YM | Directo |

---

## FASE 1: ANÁLISIS SEMANAL (Domingo)

### Paso 1 — Contexto Semanal
```
□ Abrir gráfico semanal
□ Identificar: ¿Qué vela semanal se está formando?
□ Marcar: CRT High y CRT Low de la vela semanal anterior
□ Determinar bias: ¿Alcista o bajista?
□ Marcar key levels de la semana (open semanal, old highs, old lows)
```

### Paso 2 — Market Profile
```
□ ¿El precio está cerca de un key level importante?
□ ¿Hay FVGs sin llenar?
□ ¿Hay liquidity pools (equal highs/lows) cerca?
□ ¿Hay True MSS pendiente?
```

### Paso 3 — SMT Check
```
□ Comparar activo principal vs par SMT
□ ¿Hay divergencia (Candle SMT)?
□ ¿Confirma el bias?
```

### Output de Fase 1:
```
Bias semanal: ALCISTA / BAJISTA
Key level principal: ___________
Target principal: ___________
SMT confirma: SÍ / NO
CRT pendiente: SÍ / NO
```

---

## FASE 2: ANÁLISIS DIARIO (Cada día antes de operar)

### Paso 1 — Revisar Vela Diaria
```
□ ¿Qué vela diaria estoy operando?
□ ¿Vela 1 (Acumulación), Vela 2 (Manipulación) o Vela 3 (Distribución)?
□ Si estamos en Vela 1 o Vela 2 → PREPARAR, no operar aún
□ Si estamos en Vela 3 → BUSCAR ENTRADA
```

### Paso 2 — Identificar el CRT Diario
```
□ Marcar CRT High (máximo del rango)
□ Marcar CRT Low (mínimo del rango)
□ Calcular 50% del rango
□ Determinar: ¿Turtle Soup ya ocurrió?
```

### Paso 3 — Key Level Diario
```
□ ¿Hay down-close candle gruesa antes del key level? (bullish)
□ ¿Hay up-close candle gruesa antes del key level? (bearish)
□ El key level = apertura de esa vela
```

### Paso 4 — Verificar Dirección
```
□ Bias semanal = ALCISTA → Solo busco CRTs bullish
□ Bias semanal = BAJISTA → Solo busco CRTs bearish
□ NUNCA operar contra el bias semanal
```

### Output de Fase 2:
```
Vela actual: #___ (1/2/3)
CRT High: ___________
CRT Low: ___________
50%: ___________
Key Level: ___________
Dirección: CON trend / CONTRA trend (no operar)
Setup listo: SÍ / NO
```

---

## FASE 3: EJECUCIÓN (Cuando el setup está listo)

### CONDICIONES DE ENTRADA — CRT BULLISH

```
① CONTEXTO (debe cumplirse TODO):
   □ Bias semanal alcista
   □ Vela 2 ha CERRADO (manipulación completa)
   □ CRT Low fue Turtle Souped (perforado y revertido)
   □ Key Level identificado debajo del CRT Low
   □ SMT confirma (par no tomó el low correspondiente)
   □ No hay SMT que contradiga en timeframe mayor

② ENTRADA (una de dos):
   
   OPCIÓN A — Model #1:
   □ En el LTF (1H o 15min), identificar la vela específica
     que liquidó el CRT Low
   □ Esa vela debe tener cuerpo grueso (thick down-close)
   □ Precio cierra POR ENCIMA de esa vela
   □ ENTRAR en COMPRA al cierre

   OPCIÓN B — True MSS:
   □ En el LTF: Low → High → Lower Low → Break Above High
   □ Precio retrace al área entre el high y el low del MSS
   □ ENTRAR en COMPRA en esa zona

③ GESTIÓN:
   □ Stop Loss: Debajo del low del Turtle Soup
   □ TP1 (parcial): 50% del rango CRT — SIEMPRE
   □ TP2 (final): CRT High
   □ Si el precio no alcanza el 50% y revierte → no forzar

④ INVALIDACIÓN:
   □ Cierre decisivo POR DEBAJO del Turtle Soup low → salir
   □ SMT aparece que contradice → salir o reducir
   □ El precio ya alcanzó el 50% → considerar salida
```

### CONDICIONES DE ENTRADA — CRT BEARISH

```
(Invertir todo lo anterior)

① CONTEXTO:
   □ Bias semanal bajista
   □ Vela 2 ha CERRADO
   □ CRT High fue Turtle Souped
   □ Key Level encima del CRT High
   □ SMT confirma

② ENTRADA:
   OPCIÓN A — Model #1: vela up-close gruesa, precio cierra debajo → VENDER
   OPCIÓN B — True MSS: HH → LL → Break Below Low → VENDER en retrace

③ GESTIÓN:
   □ SL: Encima del high del Turtle Soup
   □ TP1: 50% del rango CRT
   □ TP2: CRT Low

④ INVALIDACIÓN:
   □ Cierre decisivo por encima del TS high → salir
```

---

## GESTIÓN DE RIESGO

### Reglas de Tamaño de Posición
```
• Riesgo máximo por trade: 1% del capital
• Riesgo máximo por día: 2% del capital
• Riesgo máximo por semana: 4% del capital
• Máximo trades por día: 2
• Máximo trades por semana: 6

Cálculo:
  Tamaño de posición = (Capital × 1%) / (Entry - Stop Loss)
```

### Regla de "No Forzar"
```
• Si el setup no está completo → NO entrar
• Si ya hay 2 trades hoy → NO más trades
• Si perdí 2% hoy → CERRAR gráficos
• Si perdí 4% esta semana → SEMANA terminada
• Turtle Soup no está presente → NO entrar
```

---

## HORARIOS DE OPERACIÓN

### Sesión de Londres (CRT Diario)
```
• Análisis previo: 06:00 - 07:00 UTC
• Vigilar setup: 07:00 - 09:00 UTC
• Ejecución: 07:30 - 10:30 UTC
• Target típico: Cierre de vela 4H o 50% del rango
```

### Sesión de New York (CRT 4H)
```
• Análisis previo: 12:00 - 13:00 UTC
• Vigilar setup: 13:00 - 15:00 UTC
• Ejecución: 13:30 - 16:30 UTC
• Target típico: 50% + extremo opuesto del rango
```

---

## FLUJO DE DECISIÓN RÁPIDO

```
¿Bias semanal claro? ──NO──→ No operar
        │SÍ
¿Vela 2 cerró? ──NO──→ Esperar
        │SÍ
¿TS del CRT presente? ──NO──→ Esperar / No operar
        │SÍ
¿Key Level identificado? ──NO──→ No operar
        │SÍ
¿SMT confirma? ──NO──→ Reducir confianza / No operar
        │SÍ
¿Model #1 o True MSS en LTF? ──NO──→ Esperar
        │SÍ
★ ENTRAR ★
  SL = debajo del TS
  TP1 = 50%
  TP2 = Extremo opuesto
```

---

## EJEMPLO DE TRADE COMPLETO

```
FECHA: Martes, XX de XXXXX
ACTIVO: EUR/USD
SESIÓN: Londres

FASE 1 (Semanal):
  Bias: Bajista (EUR bajo resistencia, DXY fuerte)
  Key Level: 1.0850 (old low)
  Target: 1.0780 (CRT Low semanal)

FASE 2 (Diario):
  CRT High: 1.0920
  CRT Low: 1.0850
  50%: 1.0885
  Vela 2 cerró: SÍ (hizo Turtle Soup del CRT High)
  Dirección: CON trend (bajista)

FASE 3 (Ejecución):
  Model #1 en 15min:
    - Vela up-close gruesa que liquidó el CRT High (1.0925)
    - Precio cierra debajo de esa vela (1.0915)
    - ENTRADA: VENDER @ 1.0915
    - SL: 1.0930 (encima del TS high)
    - TP1: 1.0885 (50%) → Parcial 50% de la posición
    - TP2: 1.0850 (CRT Low)

RESULTADO:
  Risk: 15 pips
  Reward TP1: 30 pips (R:R 1:2)
  Reward TP2: 65 pips (R:R 1:4.3)
  Resultado: TP1 hit ✅ + TP2 hit ✅
  Journal completado: SÍ
```

---

## REGLA FINAL

> "Si dudas, NO entres. El mercado siempre dará otra oportunidad.
>  Cada rango es una nueva oportunidad. Cada día, cada semana, cada 4H.
>  Los buses pasan constantemente. No te subas al que va a chocar."
