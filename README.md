# Testeos_Potenciales

Repositorio de trabajo para agentes de Claude Code de Riesgo (no es solo de potenciales testeos: cada agente tiene su definición, sus refs y su carpeta de salidas). Hoy contiene un agente: **`riesgo-tcmp`**, que detecta, documenta y prioriza hipótesis de testeo de tarjeta de crédito Mercado Pago (TCMP) en Argentina (MLA). Todo lo que produce es **propuesta para revisión humana de Riesgo**: no decide ni activa nada.

## Cómo funciona el armado

```
.claude/
  settings.json                    # permisos del proyecto (aplican al agente)
  agents/
    riesgo-tcmp.md                 # definición del subagente (frontmatter + prompt)
    riesgo-tcmp-refs/              # material de consulta del agente
      instructivo-tcmp.md          # instructivo Testeos TCMP (17/12/2026): killers, tablas, Over30 por saldo, descartes, trampas
      grid-baseline.md             # foto v41 (15/12/2026) del Grid: refrescar
      plantilla-hipotesis.md       # ficha de 9 secciones
      familias-hipotesis.md        # familias A, B, C y criterios mínimos
      priorizacion.md              # puntajes 0–3 con pesos
      sql-esqueleto.md             # esqueletos SQL, comandos bq, convención de carpetas
riesgo-tcmp/                       # salidas del agente (una carpeta por agente)
  consultas/                       # SQL generado por el agente
  resultados/                      # salidas agregadas (CSV), nunca filas por usuario
  fichas/                          # una ficha por hipótesis
```

- **Subagente** (`.claude/agents/<nombre>.md`): frontmatter YAML (`name`, `description`, `tools`, `model`) y, debajo, el prompt con sus reglas. Claude Code lo carga **al abrir la sesión**, así que hay que abrir una sesión nueva con este repo para que aparezca como tipo de agente.
- **Refs** (`<nombre>-refs/`): archivos que el prompt le indica leer. Mantienen el prompt corto y el contenido de negocio actualizable sin tocar las reglas.
- **Permisos** (`.claude/settings.json`): `allow`/`deny` de Claude Code. La doc no admite `Bash(bq query:*)` dentro de `tools`, por eso el límite de comandos `bq` (solo `query`, `ls`, `show`, `head`; `load|mk|rm|cp|extract` denegados) vive acá. Las reglas matchean el texto del comando: no son un límite de seguridad duro. Los límites de costo (`--dry_run`, `--maximum_bytes_billed`, 100 GB) y de agregación los cumple el prompt.
- **Carpetas de trabajo** (`riesgo-tcmp/`): `consultas/` → `resultados/` → `fichas/`, con el mismo nombre base `H<N>_<tema>_<AAAAMMDD>`, para poder reproducir cada ficha.

## Cómo correrlo

1. Abrir una sesión (cloud o local) con este repo seleccionado.
2. Autenticar `bq` contra `meli-bi-data`. En cloud, un `gcloud auth login` hecho en otra máquina no llega al contenedor: cargar una credencial de solo lectura en la configuración del entorno (Network secrets o variable de entorno). Nunca pegar claves en el chat.
3. Invocar al agente `riesgo-tcmp`. Antes de la primera corrida pide confirmar en un solo mensaje: DC, buenos a MOB 6, fecha de corte y bandas de Nosis.

Definiciones confirmadas por Fede: DC = mora > 90 días hasta MOB 12; buenos MOB 6 = nunca Over30 hasta MOB 6; corte = Grid v41 (cohortes jul-2025 a ago-2026); Nosis `<300, 300–400, 400–500, 500–600, 600–700, 700+, sin score` con corte cerrado a la izquierda; † en celdas con < 5.000 emisiones o < 100 usuarios.

## Reglas clave (detalle en `riesgo-tcmp.md`)

Solo resultados agregados · solo lectura · dry run y tope de bytes antes de cada query · no instalar nada · no inventar tablas ni campos · si falla la auth, no arreglarla · todo es propuesta descriptiva, no causal.

## Cómo agregar otro agente

1. Crear `.claude/agents/<nuevo>.md` con `name`, `description`, `tools`, `model` y su prompt.
2. Crear `.claude/agents/<nuevo>-refs/` con sus referencias.
3. Crear su carpeta de salidas `<nuevo>/` en la raíz (por ejemplo `<nuevo>/consultas/`), para no mezclarla con la de `riesgo-tcmp`, y sumar sus rutas a `allow` en `.claude/settings.json`. Los permisos del proyecto se comparten entre agentes: no ampliar los de `bq` sin revisar.
4. Documentarlo en este README.

## Pendientes conocidos

- Refrescar `grid-baseline.md` contra el Grid vigente.
- No hay `*.sql` del Grid en el repo: las tablas vienen del instructivo, pero falta la query que generó el Grid para replicar los CTEs y cerrar los 916.183 testeables.
- Validar con `bq show --schema` los campos de `ah984_dash_metricas` (¿hay filas `mob = 6` y `mob = 12` para buenos MOB 6 y DC MOB 12?) y el acceso a las tablas de `SBOX_CARDSMLA`.
- Autenticación de `bq` en el entorno cloud.
