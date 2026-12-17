# Esqueletos de SQL (agregado, sin filas por usuario)

No se conocen los nombres reales de tablas y campos. **No inventarlos.** Orden de trabajo:
1. Buscar en el repo (`*.sql`) la query que generó el Grid y replicar su estructura de CTEs (universo → killers → emisiones → Nosis).
2. Si no está, descubrir el esquema con `bq ls` / `bq show --schema` o preguntarle a Fede.
3. Reemplazar los `<PLACEHOLDERS>` recién entonces.

## Convención de carpetas (raíz del repo)
- `riesgo-tcmp/consultas/`  → SQL, un archivo por query: `H<N>_<tema>_<AAAAMMDD>.sql`
- `riesgo-tcmp/resultados/` → salida agregada, mismo nombre base: `.csv` (nunca filas por usuario)
- `riesgo-tcmp/fichas/`     → una ficha por hipótesis: `H<N>_<nombre-corto>.md`

Cada ficha cita la ruta de la query y del resultado para reproducir.

## Comandos `bq` (solo lectura)
```bash
# 1) Descubrir esquema
bq ls --max_results=100 meli-bi-data:<DATASET>
bq show --schema --format=prettyjson meli-bi-data:<DATASET>.<TABLA>

# 2) Dry run SIEMPRE antes de ejecutar: reportar bytes
bq query --project_id=meli-bi-data --use_legacy_sql=false --dry_run < riesgo-tcmp/consultas/<archivo>.sql

# 3) Ejecutar solo si <= 100 GB estimados (si no, frenar y consultar). 100 GB = 107374182400 bytes
bq query --project_id=meli-bi-data --use_legacy_sql=false \
  --maximum_bytes_billed=107374182400 --max_rows=500 --format=csv \
  < riesgo-tcmp/consultas/<archivo>.sql > riesgo-tcmp/resultados/<archivo>.csv

# 4) Validar forma: encabezado y cantidad de filas (sin leer filas con identificadores)
head -1 riesgo-tcmp/resultados/<archivo>.csv
wc -l riesgo-tcmp/resultados/<archivo>.csv
```
Si el encabezado trae `user_id`, `cus_cust_id`, DNI, CUIL, score individual o una fila por usuario: **no leer el contenido**, `rm` del archivo y reescribir la query con `GROUP BY`.

Prohibido: INSERT, UPDATE, DELETE, MERGE, CREATE, DROP, ALTER, `bq load`, `bq mk`, `bq rm`, `bq cp`, `bq extract`.
Suprimir o marcar con † celdas con < 5.000 emisiones o < 100 usuarios (en SQL: `HAVING COUNT(*) >= 100` o marcar en el CSV).

## 1. Universo y embudo por hipótesis
```sql
-- Reutilizar la base de universo/killers del Grid
WITH universo AS (
  SELECT  <ID_USUARIO> AS uid, <SEGMENTO_CC> AS segmento_cc, <RATING_TC> AS rating_tc,
          <NOSIS> AS nosis, <KILLER_DURO> AS killer_duro, <OUT_RATING_TC> AS out_rating,
          <GRUPO_TESTEO_EXISTENTE> AS grupo_testeo_existente, <FLAG_TC_500K_3DE3> AS tc500k_3de3
  FROM    <BASE_UNIVERSO_GRID>            -- fecha de corte: <FECHA>
),
hip AS (
  SELECT u.*, <REGLA_HIPOTESIS> AS flag_hipotesis
  FROM universo u LEFT JOIN <FUENTE_SENAL> s USING (uid)
)
SELECT  segmento_cc, rating_tc,
        COUNT(*)                                     AS usuarios,
        COUNTIF(killer_duro = 0 AND NOT out_rating)  AS testeables,
        COUNTIF(grupo_testeo_existente = 1)          AS en_testeo_1,
        COUNTIF(grupo_testeo_existente = 2)          AS en_testeo_2,
        COUNTIF(grupo_testeo_existente = 3)          AS en_testeo_3,
        COUNTIF(tc500k_3de3)                         AS en_tc500k
FROM    hip
WHERE   flag_hipotesis
GROUP BY 1,2
HAVING  COUNT(*) >= 100;
```
Chequeo de cierre: los tres grupos del Grid, corridos con la misma lógica, deben sumar **916.183** testeables únicos a la fecha del Grid (v41). Si no cierra, avisar y frenar.

## 2. Evidencia de riesgo y madurez (cohortes con MOB cerrado)
```sql
SELECT  rating_tc, segmento_cc, flag_hipotesis,
        COUNT(*)                                   AS emisiones,
        COUNTIF(over30_m3)                         AS mora_m3,
        SAFE_DIVIDE(COUNTIF(over30_m3), COUNT(*))  AS over30_m3,
        -- Solo cohortes con MOB 6 / MOB 12 cerrado a la fecha de corte
        SAFE_DIVIDE(COUNTIF(bueno_mob6), COUNTIF(mob6_cerrado))   AS tasa_buenos_mob6,
        SAFE_DIVIDE(COUNTIF(dc_mob12),   COUNTIF(mob12_cerrado))  AS dc_mob12
FROM    <BASE_EMISIONES_CON_ATRIBUTOS_AL_EMITIR>
WHERE   fecha_emision BETWEEN <DESDE> AND <HASTA>      -- Grid: jul-2025 a ago-2026 con MOB 3 cerrado
GROUP BY 1,2,3;
```
`bueno_mob6` y `dc_mob12`: usar solo las definiciones confirmadas por Fede (umbral de mora de DC, criterio de buenos). No extrapolar MOB 12 desde MOB 3.

## 3. Nosis por bandas, universo completo
```sql
SELECT  CASE WHEN nosis IS NULL THEN 'Sin score'
             WHEN nosis < 300 THEN '<300'
             WHEN nosis < 400 THEN '300–400'
             WHEN nosis < 500 THEN '400–500'
             WHEN nosis < 600 THEN '500–600'
             WHEN nosis < 700 THEN '600–700'
             ELSE '700+' END AS banda_nosis,
        COUNT(*) AS usuarios,
        COUNTIF(testeable) AS testeables
FROM    <BASE_UNIVERSO_HIPOTESIS>
GROUP BY 1
HAVING  COUNT(*) >= 100
ORDER BY 1;
```
Confirmar con Fede las bandas y la convención de cortes (cerrado/abierto) del Grid antes de correr. Es solo un agregado por banda: el score individual nunca sale en el SELECT final.
