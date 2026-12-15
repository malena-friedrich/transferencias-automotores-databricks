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
| Silver (vista temporal) | `transf_silver_prep` | Transformación completa; se crea en el ETL y el `MERGE` inserta desde acá (solo existe durante la sesión) |

## Notebooks

DDL (crear objetos) y ETL (cargar datos) están separados para poder encadenarlos como tareas de un job. La vista temporal vive en el ETL porque solo existe dentro de su sesión.

| Orden | Notebook | Qué hace |
|---|---|---|
| 0 | `0_ddl_bronze_transferencias_autos` | Crea el esquema y la tabla Bronze |
| 1 | `0_etl_bronze_transferencias_autos` | Valida que el encabezado de cada CSV coincida con la tabla e inserta solo los archivos nuevos |
| 2 | `1_ddl_silver_transferencias_autos` | Crea el esquema y la tabla Silver. **Hace `DROP TABLE`**: borra la tabla y la deja vacía |
| 3 | `2_etl_silver_transferencias_autos` | Crea la vista temporal, `MERGE` a la tabla Silver, validaciones y las investigaciones del EDA de Silver. Requiere haber corrido antes el DDL |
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

## Cómo ejecutar

1. Subir los CSV a `/Volumes/bootcamp/landing/proyecto/`.
2. Ejecutar en orden los notebooks DDL y ETL de Bronze y luego los de Silver.
3. Para agregar meses nuevos: subir el CSV al Volume y volver a correr el ETL de Bronze y el de Silver.
4. Correr el notebook de validación para revisar los conteos y los flags.

## Estado y pendientes

- [x] EDA completo y documentado
- [x] Bronze: DDL y ETL idempotente
- [x] Silver: DDL, vista, ETL con `MERGE` y validaciones
- [x] Confirmar con el diccionario oficial qué es una fila (primer titular)
- [ ] Validar la nueva normalización del tipo y `categoria_vehiculo` después de recrear y cargar Silver, y revisar lo que queda en OTRO
- [ ] Normalizar marcas con errores de tipeo (`VW`, `VOLKWAGEN`, `M. BENZ`, etc.); primero falta el inventario completo de marcas
- [x] Interpretar `F17`: Solicitud Tipo 17 (transferencia a nombre de un comerciante habitualista o consignación)
- [ ] Interpretar `C/PEDIDO` en `tramite_tipo` (no está definido en el diccionario)
- [ ] Revisar las 315 filas de personas físicas sin ID de país de nacimiento
- [ ] Tests con filas inventadas con valores extremos
- [ ] Capa Gold (métricas por mes, provincia, marca y modelo)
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

## Documentación

- Diccionario de datos oficial de la DNRPA: `dnrpa-transferencias-autos-metadata.md`
- Hallazgos del EDA y decisiones: `hallazgos/eda-transferencias-autos-2026.md`
- Marcas: código vs. descripción: `hallazgos/marcas-automotor-codigo-vs-descripcion.md`