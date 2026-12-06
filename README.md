# transferencias-automotores-databricks

Pipeline de ingeniería de datos end-to-end en Databricks (arquitectura medallion) sobre más de 1,3 millones de transferencias de automotores de la DNRPA, enero a septiembre de 2026.

Proyecto de aprendizaje de Ingeniería de Datos: se parte de un EDA exhaustivo sobre los datos crudos y las decisiones de ese análisis son las reglas de la capa Silver.

## Fuente de datos

- **Dataset:** "Transferencias de automotores" de la Dirección Nacional de los Registros Nacionales de la Propiedad del Automotor (DNRPA), publicado como datos abiertos.
- **Formato:** un CSV por mes (`dnrpa-transferencias-autos-AAAAMM.csv`), 25 columnas, con las mismas columnas y el mismo orden en los 9 archivos (202601 a 202609).
- **Qué es una fila:** según el diccionario oficial, un trámite de transferencia con los datos del vehículo y del **primer titular** (no de todos los titulares).
- **Volumen:** 1.378.157 filas.

## Arquitectura

```
Landing (Volume)  ->  Bronze (Delta)  ->  Silver (Delta)  ->  Gold (pendiente)
CSV crudos            todo texto           tipado, limpio,      métricas / modelo
                      + auditoría          con flags de calidad  analítico
```

Plataforma: Databricks Free Edition, Unity Catalog, catálogo `bootcamp`.

| Capa | Objeto | Descripción |
|---|---|---|
| Landing | `/Volumes/bootcamp/landing/proyecto/` | CSV originales, sin tocar |
| Bronze | `bootcamp.bronze.transferencias_autos_bronze` | Las 25 columnas como texto, sin filtros, más `_rescued_data`, `_archivo_origen` y `_ingesta_ts` |
| Silver | `bootcamp.silver.transferencias_autos` | Tipado, normalizado, con columnas derivadas y `dq_problemas` |
| Silver (vista) | `bootcamp.silver.v_transferencias_autos_prep` | Transformación completa; el ETL inserta desde acá |

## Notebooks

DDL (crear objetos) y ETL (cargar datos) están separados para poder encadenarlos como tareas de un job.

| Orden | Notebook | Qué hace |
|---|---|---|
| 0 | `0_ddl_bronze_transferencias_autos` | Crea el esquema y la tabla Bronze |
| 1 | `0_etl_bronze_transferencias_autos` | Valida que el encabezado de cada CSV coincida con la tabla e inserta solo los archivos nuevos |
| 2 | `1_ddl_silver_transferencias_autos` | Crea el esquema, la tabla Silver y la vista de transformación |
| 3 | `2_etl_silver_transferencias_autos` | `MERGE` de la vista a la tabla Silver y control de conteos |
| 4 | `3_validacion_silver_transferencias_autos` | Chequeos de calidad y consultas de negocio |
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
- **Filas idénticas = flotas, no duplicados.** Hay 4.240 filas en grupos idénticos, sobre todo personas jurídicas comprando varios vehículos iguales el mismo día. Se conservan con `hash_fila` + `repeticion` y la columna `filas_identicas`.
- **Carga idempotente:** `MERGE` con clave `hash_fila` + `repeticion` y solo `WHEN NOT MATCHED THEN INSERT`. No se usa SCD2 porque son hechos, no una dimensión que cambia.
- **Tipado estricto:** `try_to_date` y `TRY_CAST` (si no se puede convertir, NULL en vez de error).
- **`COUNT(*)` es la medida** ("transferencias registradas"). El porcentaje de titularidad no se usa como peso.
- **Jurídicas:** `No aplica` se conserva en género y país de nacimiento; `titular_anio_nacimiento` queda NULL.
- **Marca:** se agrupa por descripción, no por código (el código no es un identificador confiable).
- **Año de modelo válido:** de 1930 a (año del trámite + 1). **Edad válida:** 18 a 110. Fuera de rango queda NULL en la columna derivada más el flag.
- **`rol_comerciante`:** `COMERCIANTE_COMPRA`, `COMERCIANTE_VENDE` o `SIN_COMERCIANTE`, derivado del texto de `tramite_tipo` ("A COM. HAB" / "DE COM. HAB"). Es una definición propia del proyecto, no oficial; se validó con los datos (compras de comerciantes: 92,6% jurídicas; ventas: 97,3% físicas).
- **`categoria_vehiculo`:** categoría derivada del texto de `automotor_tipo_descripcion` sin reemplazarlo (ver pendientes).

## Cómo ejecutar

1. Subir los CSV a `/Volumes/bootcamp/landing/proyecto/`.
2. Ejecutar en orden los notebooks DDL y ETL de Bronze y luego los de Silver.
3. Para agregar meses nuevos: subir el CSV al Volume y volver a correr el ETL de Bronze y el de Silver.
4. Correr el notebook de validación para revisar los conteos y los flags.

## Estado y pendientes

- [x] EDA completo y documentado
- [x] Bronze: DDL y ETL idempotente
- [x] Silver: DDL, vista, ETL con `MERGE` y validaciones
- [ ] Normalizar `automotor_tipo_descripcion` y ampliar `categoria_vehiculo` (pasajeros, casa rodante, camión, remolque, especial); hoy hay miles de descripciones con errores de tipeo y abreviaturas
- [ ] Normalizar marcas con errores de tipeo (`VW`, `VOLKWAGEN`, `M. BENZ`, etc.)
- [ ] Interpretar `F17` (Solicitud Tipo 17, trámites de comerciantes habitualistas) y `C/PEDIDO` en `tramite_tipo`
- [ ] Revisar las 315 filas de personas físicas sin ID de país de nacimiento
- [ ] Tests con filas inventadas con valores extremos
- [ ] Capa Gold (métricas por mes, provincia, marca y modelo)
- [ ] Orquestar todo como un job de Databricks

## Documentación

- Diccionario de datos oficial de la DNRPA: `dnrpa-transferencias-autos-metadata.md`
- Hallazgos del EDA y decisiones: `hallazgos/eda-transferencias-autos-2026.md`
- Marcas: código vs. descripción: `hallazgos/marcas-automotor-codigo-vs-descripcion.md`