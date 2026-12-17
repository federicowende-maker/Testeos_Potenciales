# Familias de hipótesis y cómo explorarlas

Para cada hipótesis, el SQL es agregado (GROUP BY por rating TC, segmento CC, banda Nosis, cohorte de emisión). Nunca devolver filas por usuario.

## A. Compras en Marketplace (12, 18 y 24 meses)
Variantes a barrer, siempre las tres ventanas para ver si la señal es estable:
- Frecuencia: cantidad de órdenes pagadas (p. ej. 0, 1–2, 3–5, 6–11, 12+).
- Recencia: meses desde la última compra.
- Monto: GMV total y ticket promedio por tramos; relación con el monto de línea simulada.
- Constancia: meses con al menos una compra sobre la ventana (p. ej. 3 de 3 como en el eje TC +$500k).
- Mix de pago: % de compras con TC/TD propia, saldo MP, TC externa, efectivo.
- Calidad de la experiencia: devoluciones, reclamos, contracargos.
Pregunta clave: ¿agrega algo sobre el eje "compradores ML con TC > $500k 3 de 3" o es solapamiento?

## B. Uso de tarjetas externas en el ecosistema
- Presencia y antigüedad de TC externa usada en ML/MP.
- Peso de la TC externa en el total pagado y estabilidad mes a mes.
- Uso en cuotas, ticket y recurrencia.
- Relación con el killer blando "mal score externo" / "sin experiencia": ¿la TC externa funciona como señal de experiencia que compensa?
Cuidado: puede ser señal opuesta según el emisor y la cuotificación; segmentar antes de concluir.

## C. Otras señales con respaldo histórico
Solo entran si hay evidencia agregada previa (Grid, BAU, análisis anteriores) que las respalde. Ejemplos a evaluar: antigüedad y uso de cuenta MP, uso de QR/transferencias, inversiones, historial de financiamiento previo y pago, relación con CC. Si no hay respaldo, listarlas como "a explorar" sin ficha.

## Ya descartado por el equipo (no ordena por usuario)
Heavy users de Marketplace · gasto con TC de otros bancos · power user de la app · Tier/NISE · Nosis 600+ · inversiones · créditos MP, préstamo personal, BNPL y seguros (tienen más mora). Detalle en `instructivo-tcmp.md` §6. Una variante de A o B que caiga acá solo pasa como hipótesis si documenta qué agrega y por qué no repite el descarte (p. ej. otra ventana, otra medición de constancia o peso sobre el total pagado).
La "Propuesta C" (dinero en cuenta >= 50% del gasto en MP, ~2,45M incrementales con Nosis 300+) no está en el Grid: medir solapamiento contra ella.

## Criterios mínimos para que algo califique como hipótesis
1. Regla reproducible con definiciones explícitas.
2. Volumen testeable incremental relevante después de killers.
3. Mecanismo de negocio plausible para que ordene riesgo.
4. Evidencia agregada que se sostenga a igual rating TC × segmento (no solo mezcla), con las tres métricas (Over30 por saldo, % usuarios en mora, $ en mora por tarjeta) y ratings evaluables (>= 1.000 emitidos por grupo, >= 40 malos).
5. Cobertura de cohortes declarada (MOB 3, 6, 12).
