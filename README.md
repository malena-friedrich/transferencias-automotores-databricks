# transferencias-automotores-databricks

Pipeline de ingeniería de datos end-to-end en Databricks (arquitectura medallion) sobre más de 1,3 millones de transferencias de automotores de la DNRPA, enero a septiembre de 2026.

Proyecto de aprendizaje de Ingeniería de Datos: se parte de un EDA exhaustivo sobre los datos crudos y las decisiones de ese análisis son las reglas de la capa Silver.

## Fuente de datos

- **Dataset:** "Transferencias de automotores" de la Dirección Nacional de los Registros Nacionales de la Propiedad del Automotor (DNRPA), publicado como datos abiertos.
- **Formato:** un CSV por mes (`dnrpa-transferencias-autos-AAAAMM.csv`), 25 columnas, con las mismas columnas y el mismo orden en los 9 archivos (202601 a 202609).
- **Volumen:** 1.378.157 filas.

### Qué es una fila (granularidad)

Una fila es **un trámite de transferencia con los datos del vehículo y de su primer titular** (no de todos los titulares), según el diccionario oficial de la DNRPA.

- En el EDA lo habíamos inferido de forma indirecta (con los porcentajes de titularidad) y quedó pendiente de confirmar; el diccionario lo confirmó.
- Por eso `COUNT(*)` es la medida: "transferencias registradas". El porcentaje de titularidad es el del primer titular y no se usa como peso.
- Una copropiedad **no genera filas extra**: el 4,9% de filas con porcentaje menor a 100 solo indica que el primer titular no adquirió el 100%.
- El dataset no trae patente ni ID de trámite, así que no hay clave natural.

## Arquitectura

```
Landing (Volume)  →  Bronze (Delta)  →  Silver (Delta)  →  Gold (Delta)
CSV crudos            todo texto           tipado, limpio,      modelo dimensional
                      + auditoría          con flags de calidad  star schema (Kimball)
```

Plataforma: Databricks Free Edition, Unity Catalog, catálogo `bootcamp`.

| Capa | Objeto | Descripción |
|---|---|---|
| Landing | `/Volumes/bootcamp/landing/proyecto/` | CSV originales, sin tocar |
| Bronze | `bootcamp.bronze.transferencias_autos_bronze` | Las 25 columnas como texto, sin filtros, más `_rescued_data`, `_archivo_origen` y `_ingesta_ts` |
| Silver | `bootcamp.silver.transferencias_autos` | Tipado, normalizado, con columnas derivadas y `dq_problemas` |
| Gold | `bootcamp.gold.*` | Modelo dimensional estrella: 1 tabla de hechos, 7 dimensiones, 1 OBT (vista) |

### Modelo dimensional (Gold)

Esquema estrella diseñado con metodología Kimball. Las claves primarias son surrogate keys generadas con `IDENTITY`.

**Tabla de hechos:**
- `fact_transferencias` — una fila por trámite de transferencia válido (`fila_valida = true` en Silver). Contiene las foreign keys a todas las dimensiones y las medidas del trámite.

**Dimensiones:**
- `dim_fecha` — dimensión de fecha con atributos de año, mes, trimestre, día de la semana, etc. Se usa como role-playing dimension para `fecha_tramite` y `fecha_inscripcion_inicial`.
- `dim_vehiculo` — marca, modelo, tipo de vehículo, categoría, origen y año de modelo.
- `dim_titular` — tipo de persona, género, país de nacimiento y edad.
- `dim_registro_seccional` — registro donde se realizó el trámite. **Implementa SCD Tipo 2** con `fecha_desde`, `fecha_hasta` y `es_vigente` para rastrear cambios de descripción a lo largo del tiempo.
- `dim_tramite` — tipo de solicitud y tipo de trámite.
- `dim_comerciante` — junk dimension con `rol_comerciante` (agencia comprando, vendiendo o sin intermediario).
- `dim_ubicacion` — provincia del registro seccional.

**Vista analítica:**
- `obt_transferencias` — One Big Table (vista) que une la fact con todas las dimensiones. Se actualiza automáticamente al crecer cualquier tabla base.

### Optimización

Se aplicó **Liquid Clustering** (`CLUSTER BY`) a la tabla de hechos sobre `fecha_tramite_id` y `registro_id`.

Se incluyó un notebook de benchmark comparativo:
- Se multiplicaron los datos ×100 (~130M filas) para simular volumen de producción.
- Se comparó el rendimiento de consultas sobre la OBT con y sin Liquid Clustering.
- Resultado: **~12% de mejora** en queries selectivos por fecha, con solo 4 archivos Parquet. En producción, con miles de archivos, la mejora escala significativamente por data skipping.
- Ventaja sobre ZORDER: las columnas de clustering se pueden cambiar en cualquier momento con `ALTER TABLE ... CLUSTER BY` sin recrear la tabla.

## Notebooks

DDL (crear objetos) y ETL (cargar datos) están separados para poder encadenarlos como tareas de un job. La vista temporal vive en el ETL porque solo existe dentro de su sesión.

| Orden | Notebook | Qué hace |
|---|---|---|
| 0 | `0_bronze/0_ddl_bronze_transferencias_autos` | Crea el esquema y la tabla Bronze |
| 1 | `0_bronze/0_etl_bronze_transferencias_autos` | Valida que el encabezado de cada CSV coincida con la tabla e inserta solo los archivos nuevos |
| 2 | `1_silver/1_ddl_silver_transferencias_autos` | Crea el esquema y la tabla Silver. **Hace `DROP TABLE`**: borra la tabla y la deja vacía |
| 3 | `1_silver/1_etl_silver_transferencias_autos` | Crea la vista temporal, `MERGE` a la tabla Silver, validaciones y las investigaciones del EDA de Silver. Requiere haber corrido antes el DDL |
| 4 | `2_gold/2_ddl_gold_transferencias_autos` | Crea el esquema Gold y las 7 tablas de dimensiones + la tabla de hechos |
| 5 | `2_gold/2_etl_gold_transferencias_autos` | Staging → dimensiones (SCD1 y SCD2) → fact → OBT → validaciones → consultas analíticas |
| 6 | `2_gold/3_optimizacion_benchmark_gold` | Benchmark de Liquid Clustering: tablas ×100, comparación de rendimiento, aplicación a la fact real |
| - | `EDA_bronze_Transferencias_Autos_2026` | EDA completo sobre Bronze; origen de las decisiones |

Los nombres y las rutas pueden diferir de los de este repo; ajustar la tabla a la estructura real.

## Decisiones de diseño

**Bronze**
- Todo como texto (`inferColumnTypes => false`): Bronze no interpreta, solo guarda.
- Sin filtros ni correcciones. Se agregan columnas de auditoría (archivo de origen y momento de ingesta).
- Carga idempotente a nivel de archivo: el `INSERT` excluye los archivos cuyo `_archivo_origen` ya está en la tabla. Correrlo dos veces no duplica datos.
- Si cambia el nombre o el orden de una columna en un archivo nuevo, el proceso falla a propósito.

**Silver**
- **No se borra ninguna fila: se marca.** La columna `dq_problemas` lista los problemas de cada fila (año de modelo fuera de rango, fecha inválida, edad fuera de 18 a 110, etc.) y la exclusión se decide en Gold.
- **Filas idénticas: se conservan, no se borran.** Hay 4.240 filas en grupos idénticos: 84% de personas jurídicas (por ejemplo, hasta 14 vehículos iguales el mismo día en el mismo registro) y 16% de físicas. Lo interpretamos como compras de flota o stock, pero es una interpretación: sin patente no se puede comprobar. Las filas repetidas de personas físicas siguen siendo ambiguas (dos autos iguales o doble carga). Se numeran con `hash_fila` + `repeticion` y se cuentan en `filas_identicas`.
- **Carga idempotente:** `MERGE` con clave `hash_fila` + `repeticion` y solo `WHEN NOT MATCHED THEN INSERT`. No se usa SCD2 porque son hechos, no una dimensión que cambia.
- **Tipado estricto:** `try_to_date` y `TRY_CAST` (si no se puede convertir, NULL en vez de error).
- **`COUNT(*)` es la medida** ("transferencias registradas"). El porcentaje de titularidad no se usa como peso.
- **Jurídicas:** `No aplica` se conserva en género y país de nacimiento; `titular_anio_nacimiento` queda NULL.
- **Marca:** se agrupa por descripción, no por código (el código no es un identificador confiable).
- **Año de modelo válido:** de 1930 a (año del trámite + 1). **Edad válida:** 18 a 110. Fuera de rango queda NULL en la columna derivada más el flag.
- **`rol_comerciante`:** `COMERCIANTE_COMPRA`, `COMERCIANTE_VENDE` o `SIN_COMERCIANTE`, derivado del texto de `tramite_tipo` ("A COM. HAB" / "DE COM. HAB"). Es una definición propia del proyecto, no oficial; se validó con los datos (compras de comerciantes: 92,6% jurídicas; ventas: 97,3% físicas).
- **Tipo de vehículo:** `automotor_tipo_descripcion` se normaliza (mayúsculas, sin tildes, sin prefijo numérico, `PTAS` → `PUERTAS`, `PICK UP` → `PICK-UP`, `CHASSIS` → `CHASIS`, `CON CABINA` → `C/CABINA`). El texto original sigue disponible en Bronze.
- **`categoria_vehiculo`:** AUTO, PICK-UP, UTILITARIO, PASAJEROS, CASA RODANTE, CAMION, REMOLQUE, ESPECIAL y OTRO (NULL si `SIN ESPECIFICACION`). Son reglas por palabra clave, evaluadas en orden. Las descripciones que no describen un vehículo (solo números, `BLANK`, una marca escrita en el tipo) van a OTRO y se marcan con `tipo_vehiculo_invalido`.
- **Valores del diccionario:** `titular_tipo_persona` puede ser `No identificada` y `titular_genero` `No identificado`. `Protocolo 21` es un origen con arancel nacional pero inscripto con certificado de importación.

**Gold**
- **Modelo estrella (Kimball)** con surrogate keys (`IDENTITY`). Las claves de negocio originales se mantienen en cada dimensión para trazabilidad.
- **Solo filas válidas:** la tabla de hechos filtra `fila_valida = true` de Silver.
- **Dimensiones SCD Tipo 1** (INSERT con NOT EXISTS): se cargan una vez y no se actualizan. Si cambia un dato, se recarga la tabla.
- **`dim_registro_seccional` con SCD Tipo 2:** rastrea cambios de descripción. El MERGE expira la versión anterior (`es_vigente = false`, `fecha_hasta`) e inserta la nueva versión vigente.
- **`dim_fecha` como role-playing dimension:** la misma tabla sirve para `fecha_tramite` y `fecha_inscripcion_inicial`.
- **`dim_comerciante` como junk dimension:** agrupa los 3 valores posibles de `rol_comerciante` sin ensuciar la fact.
- **OBT como vista:** no duplica datos, se actualiza automáticamente al crecer las tablas base.
- **Liquid Clustering** sobre la fact: `CLUSTER BY (fecha_tramite_id, registro_id)`. Benchmark incluido con resultados documentados.

## Cómo ejecutar

1. Subir los CSV a `/Volumes/bootcamp/landing/proyecto/`.
2. Ejecutar en orden los notebooks DDL y ETL de Bronze, luego los de Silver.
3. Ejecutar el DDL de Gold y luego el ETL de Gold.
4. (Opcional) Correr el notebook de optimización/benchmark.
5. Para agregar meses nuevos: subir el CSV al Volume y volver a correr los ETL de Bronze, Silver y Gold en ese orden.

## Estado y pendientes

- [x] EDA completo y documentado
- [x] Bronze: DDL y ETL idempotente
- [x] Silver: DDL, vista, ETL con `MERGE` y validaciones
- [x] Confirmar con el diccionario oficial qué es una fila (primer titular)
- [x] Gold: modelo dimensional estrella (7 dimensiones + fact + OBT)
- [x] Gold: SCD Tipo 2 en `dim_registro_seccional`
- [x] Gold: validaciones del modelo (claves, conteos, SCD2)
- [x] Gold: consultas analíticas (top marcas, estacionalidad, edad, comerciantes, provincias)
- [x] Gold: Liquid Clustering + benchmark comparativo
- [ ] Normalizar marcas con errores de tipeo (`VW`, `VOLKWAGEN`, `M. BENZ`, etc.); primero falta el inventario completo de marcas
- [ ] Interpretar `C/PEDIDO` en `tramite_tipo` (no está definido en el diccionario)
- [ ] Revisar las 315 filas de personas físicas sin ID de país de nacimiento
- [ ] Tests con filas inventadas con valores extremos
- [ ] Orquestar todo como un job de Databricks

## Limitaciones conocidas

- Solo se ve al **primer titular** de cada trámite: no se pueden analizar las copropiedades completas.
- No hay patente ni ID de trámite: no se puede probar que dos filas idénticas sean vehículos distintos.
- Son **transferencias registradas**, no ventas. No hay precios ni montos.
- `rol_comerciante` es una definición propia del proyecto (texto de `tramite_tipo`), validada con los datos pero no oficial.
- `modelo_base` (primera palabra del modelo) es una aproximación: `GRAND VITARA` queda como `GRAND`.
- `categoria_vehiculo` se basa en palabras clave del texto de descripción: puede haber vehículos mal clasificados en casos raros.
- Hay nueve meses de un solo año: sirve para ver una dirección, no para proyectar tendencias.

## Glosario breve

- **Solicitud Tipo 08:** formulario de transferencia común. Con ese trámite, el arancel está exento si el vehículo se revende dentro de los 90 días hábiles.
- **Solicitud Tipo 17 (F17):** formulario para transferencias a nombre de un comerciante habitualista (agencia) o consignación. Se paga un arancel diferencial, no rige el plazo de 90 días hábiles y no se emite título ni cédula.
- **Comerciante habitualista:** persona o empresa inscripta en el Registro de Comerciantes Habitualistas de la DNRPA.
- **Surrogate key:** clave primaria sintética generada con `IDENTITY` en cada dimensión. No depende de los datos de origen.
- **SCD Tipo 2 (Slowly Changing Dimension):** técnica para mantener historial de cambios en una dimensión. La versión anterior se marca como no vigente y se inserta una nueva fila con los datos actualizados.
- **OBT (One Big Table):** vista que une la tabla de hechos con todas sus dimensiones, lista para consultas analíticas sin necesidad de escribir JOINs cada vez.
- **Liquid Clustering:** técnica de optimización de Delta Lake que organiza los datos en archivos Parquet agrupados por las columnas elegidas, permitiendo data skipping (saltar archivos irrelevantes en cada query).

## Documentación

- Diccionario de datos oficial de la DNRPA: `dnrpa-transferencias-autos-metadata.md`
- Hallazgos del EDA y decisiones: `hallazgos/eda-transferencias-autos-2026.md`
- Marcas: código vs. descripción: `hallazgos/marcas-automotor-codigo-vs-descripcion.md`
