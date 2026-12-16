# Referencia: Grid "TCMP MLA | Resumen ejecutivo: potenciales testeos"

Fuente: https://grid.adminml.com/d/01M919PAJ62J82Y0VK28H7A83Z/view (v41 al 15/12/2026; owner fwende). Contenido real en `/raw`.
Bases: CC A–C y 24x al 08/12/2026 · TC +$500k al 04/12/2026 · sin oferta TC al 07/12/2026 · generado el 10/12/2026 · BigQuery `meli-bi-data`.
> ⚠️ **Esto es una foto (v41, 15/12/2026), no la fuente de verdad.** Hay que refrescarla contra el Grid antes de usarla. Desde la nube `grid.adminml.com` está bloqueado por el proxy: pedirle a Fede que confirme la versión vigente o pegue el contenido de `/raw`. Anotar siempre versión y fecha de bases en cada ficha.

## Los tres testeos existentes (grupos MECE, en este orden)

Cada usuario cae en un solo grupo, así que se pueden sumar.

| # | Grupo | Testeables | Con Nosis 300–400 | Con convivencia CC | Over30 M3 esperado vs resto |
|---|-------|-----------:|------------------:|-------------------:|-----------------------------|
| 1 | Mejores ratings CC (A–C estable 3 meses) | 490.614 | 135.937 | 252.065 | 1,09% vs 1,59% (todos); 1,60% vs 1,82% (Nosis 300–400) |
| 2 | Propuesta CC 24x, sin A–C | 12.703 | 2.654 | 10.315 | 0,33% vs 1,34% (señal débil, base chica) |
| 3 | Propuesta CC 12x, sin A–C ni 24x | 412.866 | 133.507 | 149.272 | 0,70% vs 1,82% (ordena fuerte, -62%); Nosis 300–400: 0,72% vs 2,46% |

Total únicos testeables: 916.183 (272.098 con Nosis 300–400). El overview de la versión menciona además el eje "compradores ML con TC > $500k 3 de 3"; cualquier hipótesis de Marketplace/TC externa debe chequearse contra él.

## Mecánica del embudo

- Universo: usuarios sin oferta TC (incluye TC cancelada).
- Killers corridos en el orden de la política (00 Merchant → 31 Tucumán, después simulación de línea); cada usuario queda en el primer killer que lo corta. Hay una segunda vista con **todos** los flags por usuario.
- **Killers duros** (sacan al usuario): merchant, irregularidad de deuda, restricciones/UIF, apps, GC, TC cancelada, out rating TC, TRF y propuesta cancelada, otros/operativo.
- **Out rating TC** (cuenta como killer duro): Activation A1–A5 (B1 no se enciende en BAU); Repeat activo y dormido A2, A3, A4 y B1.
- **Killers blandos** (el usuario queda testeable): mal score externo, sin experiencia, convivencia CC (upsell MxP, heavy user CC, activation/repeat recientes).
- Testeables = usuarios con killer blando, sin killer duro ni out rating.

Ejemplo de embudo (grupo 1, usuarios): 3.365.160 total → −315.677 merchants → −31.585 irregularidad deuda → −38.756 restricciones/UIF → −472.027 mal score externo → −31.403 sin experiencia → −294.293 out rating TC → −164.670 convivencia CC → −12.531 otros → TC emitida / pending / control → 668.100 a testear (vista por primer killer).

## Metodología de evidencia

- Over30 M3 de TC emitidas jul-2025 a ago-2026 con MOB 3 cerrado (BAU y tests), con atributos al emitir: rating CC, cuotas máx. de la última propuesta CC y Nosis.
- Esperado = Over30 de emitidas del mismo grupo, ponderado por la mezcla de rating TC de los usuarios testeables.
- Control de mezcla: comparación a igual rating TC (A1–B1) × segmento CC (Activation, Repeat activo, Repeat dormido). Si el grupo queda por debajo del resto en cada celda, la diferencia no es mezcla.
- † = menos de 5.000 emisiones.
- Advertencias del Grid: descriptivo, no causal; cualquier activación requiere validación de Riesgo; las emisiones históricas pasaron la política vigente y los testeables no.

## Hallazgos del Grid que condicionan nuevas hipótesis

- El rating CC ordena el Over30, pero dentro de Nosis 300–400 la diferencia se achica y A4 queda peor que el resto.
- 12x sin A–C ni 24x es la oportunidad más clara: ordena en cada rating TC de A2 a B1 y en los tres segmentos (Activation A5: 0,87% vs 3,49%).
- A5 y B1 concentran el Over30 alto (A5 ~2%, B1 ~2–3% en emisiones históricas); cualquier hipótesis que cargue volumen ahí necesita evidencia fuerte.
