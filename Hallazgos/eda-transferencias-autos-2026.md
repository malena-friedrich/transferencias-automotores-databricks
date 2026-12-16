# EDA de transferencias de autos 2026: hallazgos

**Fuente:** DNRPA, transferencias de automotores, un CSV por mes (202601 a 202609)
**Tabla Bronze:** `bootcamp.bronze.transferencias_autos_bronze` (1.378.157 filas)
**Tabla Silver (prueba):** `bootcamp.silver.transferencias_autos` (script `silver_transferencias_autos.sql`)
**Última actualización:** 2026-11-23
**Hallazgo aparte sobre marcas:** ver `hallazgos/marcas-automotor-codigo-vs-descripcion.md`
**Estado:** EDA corrido completo en Databricks por Male (notebook con resultados y comentarios incorporado acá). Las reglas de la sección 11 son decisiones de Male y son la base de Silver.

Todo lo que dice "hipótesis" o "pendiente" no está confirmado con los datos o con documentación del dataset.

## 1. Carga y lectura

- Los 9 CSV tienen las mismas 25 columnas, con los mismos nombres y en el mismo orden.
- 0 filas rescatadas (`_rescued_data`) en todos los archivos. Las fechas de cada archivo caen dentro de su mes (0 filas de otro mes en los 9 archivos).
- Filas por archivo (días con trámites): 202601: 153.373 (27) | 202602: 130.998 (23) | 202603: 154.254 (26) | 202604: 155.028 (26) | 202605: 144.225 (26) | 202606: 155.790 (26) | 202607: 157.646 (27) | 202608: 156.072 (26) | 202609: 170.771 (26).
- Por día con trámites el volumen es parejo (5.547 a 6.003); septiembre sube a 6.568. Febrero es bajo por tener menos días hábiles, no por menor actividad diaria.
- **Decisión de Bronze:** una sola tabla, todo como texto (`inferColumnTypes => false`), sin filtros, con `_archivo_origen` y `_ingesta_ts`. Meses nuevos con `COPY INTO` (no duplica archivos ya cargados). El tipado y la limpieza van en Silver, no en Bronze.

## 2. Datos faltantes (resultados completos)

- Ninguna columna supera el 10% de vacíos + "No aplica".
- Vacíos por columna: `titular_pais_nacimiento_id` 84.811 (6,15%) | `automotor_tipo_codigo` 31.613 (2,29%) | `registro_seccional_descripcion` y `registro_seccional_provincia` 22.065 (1,60%) | `automotor_modelo_codigo` 17.866 (1,30%) | `automotor_marca_codigo` 10.833 (0,79%) | `automotor_anio_modelo` 7.078 (0,51%) | `automotor_uso_descripcion` 73 | `automotor_uso_codigo` 68 | `titular_anio_nacimiento` 55 | `titular_domicilio_localidad` 33 | `fecha_inscripcion_inicial` 8 (solo espacios, no NULL; se detectan con `TRIM(col) = ''`).
- Marca, modelo, tipo de vehículo, origen, tipo de persona, tipo de trámite, fecha de trámite y porcentaje: 0 vacíos.
- `registro_seccional_provincia` aparece como `null` en 22.065 filas (1,6%); mismo conteo que la descripción del registro.
- `titular_genero` y `titular_pais_nacimiento`: 84.496 valores `No aplica` en cada una, igual a la cantidad de personas jurídicas. **Decisión de Male: se mantienen como `No aplica`** para poder separar las métricas de personas jurídicas.
- `titular_pais_nacimiento_id`: 84.811 vacíos, 315 más que las jurídicas. Pendiente de analizar.
- Las 5 conversiones de tipo (`tramite_fecha`, `fecha_inscripcion_inicial`, `automotor_anio_modelo`, `titular_anio_nacimiento`, `titular_porcentaje_titularidad`): **0 fallas** con `TRY_CAST`.
- `fecha_inscripcion_inicial`: el máximo de antigüedad es 126,4 años, que corresponde a un `1900-01-01` (probable relleno, una Renault Trafic modelo 1997). Sin otras fechas absurdas en el top 10 (los siguientes son autos reales de 1927 a 1962). Pendiente: contar cuántos `1900-01-01` hay en total.

## 3. Diseño de la limpieza (EDA y Silver)

- Tipado estricto (`try_to_date` con `yyyy-MM-dd`, `TRY_CAST`), más una columna `dq_problemas` (lista de problemas por fila) y reglas de rango.
- Las columnas derivadas (antigüedad, edad) se calculan solo con valores plausibles.
- No se descarta ninguna fila: se marca. La exclusión se decide en Gold.
- Si cambia el nombre de una columna en archivos futuros, el proceso debe fallar (comportamiento deseado).
- La vista temporal `transf_clean` y la tabla Silver de prueba reproducen este diseño. Silver **todavía no corrió en Databricks** al escribir esto: se validan con las consultas V1 a V8 del script.
- Cobertura de filas válidas (reglas de la vista original): 1.370.342 de 1.378.157 (99,43%).

## 4. Tipo de vehículo

- Top: SEDAN 5 PUERTAS 23,2% + SEDAN 5 PTAS 9,9% (son lo mismo), SEDAN 4 PUERTAS 12,2% + 4 PTAS 7,5%, PICK-UP 11,0% + PICK UP 1,1%.
- Variantes del mismo valor: `PTAS` y `PUERTAS`, `PICK UP` y `PICK-UP`. Resuelto al normalizar (`SEDAN 5 PUERTAS` pasa a 33,1%).
- `CHASIS C/CABINA` y `CHASIS CON CABINA` son lo mismo (sin unificar todavía). `BERLINA 5 PUERTAS` posiblemente equivale a `SEDAN 5 PUERTAS` (sin confirmar).
- El dataset **no es solo de autos de pasajeros**: incluye pick-ups (~16%), utilitarios (~4%) y pesados/remolques (~4%: camiones, tractores, acoplados, ómnibus, chasis). Aproximado.
- Columna derivada `categoria_vehiculo` (AUTO, PICK-UP, UTILITARIO, PESADO / REMOLQUE, OTRO; NULL si "SIN ESPECIFICACION"), sin reemplazar `automotor_tipo_descripcion`. Pendiente: revisar qué cae en `OTRO` (query V6).
- Uso del automotor: Privado 99,42%, Público 0,40%, Oficial 0,10%, No declarado 0,07%, vacío 0,01%. Casi no aporta para analizar.

## 5. Titularidad: qué es una fila (decisión de granularidad)

- El porcentaje es menor a 100 en 67.476 filas (4,9%); el 95,1% está al 100%. Los valores más comunes: 100 (95,10%), 50 (4,57%), 33,34 / 25 / 75 / 34 / 33,33 (menos de 0,1% cada uno).
- **Se descartó la hipótesis** de que los porcentajes de una transferencia suman 100. Prueba indirecta con una clave aproximada: de 66.804 grupos con alguna fila parcial, 61.344 suman menos de 100 (61.483 filas), 5.157 suman más de 100 (10.532 filas) y solo 303 suman 100 (606 filas, 0,04% de la tabla).
- **Conclusión de Male (lectura B):** cada fila es una transferencia que corresponde a un titular. Una fila es una titularidad adquirida, lo más cercano a "una transferencia" que tiene el dataset. **`COUNT(*)` es la medida principal** y se llama "transferencias registradas". `SUM(peso)` **no** equivale a transferencias. Una compra conjunta de dos personas serían dos filas (caso raro: 606 filas).
- Prueba indirecta, no hay patente. Conviene confirmarla con el diccionario del dataset en datos.gob.ar.
- La copropiedad varía por modelo (3,1% en Corsa, 7,0% en Corolla; promedio 4,9%). El ranking de los 15 modelos principales no cambia al filtrar al 100%, pero filtrar subestimaría a los modelos con más copropiedad.
- **Decisión:** conservar todas las filas; guardar el porcentaje original y la bandera `es_transferencia_parcial` (porcentaje < 100). Se descarta usar `peso` como cantidad de transferencias.

## 6. Duplicados

- Con las 25 columnas: 1.704 grupos repetidos, 4.240 filas, 2.536 filas extra (0,18% de la tabla).
- Con claves más laxas el número se infla por coincidencias (8 columnas: 15.757 filas extra; 12 columnas: 2.732).
- Desglose de las 2.536 filas extra: **personas jurídicas 2.199** (1.006 en grupos de 3 a 5, 936 en grupos de 2, 256 en grupos de 6 o más, 1 al 50%) y **personas físicas 337** (239 al 100% en grupos de 2, 48 al 50% en grupos de 2, el resto copropiedades varias).
- Los grupos más grandes son personas jurídicas al 100% con el mismo modelo (hasta 14 vehículos idénticos el mismo día en el mismo registro: Hilux, Celta, Amarok, Berlingo): flotas, no duplicados.
- **Decisión de Male: no borrar nada.** Los "duplicados" son compras de flota de personas jurídicas (misma marca y modelo). En Silver se agrega la columna `filas_identicas` (cuántas filas idénticas comparten la misma clave), sin bandera de duplicado.
- Las 337 filas físicas repetidas siguen siendo ambiguas (doble carga o dos autos iguales). Sin patente no se resuelve.

## 7. Comerciantes habitualistas (concesionarias y agencias)

- Un comerciante habitualista es una persona (humana o jurídica) inscripta en el Registro de Comerciantes Habitualistas de la DNRPA. Compra y vende autos como actividad habitual. **No es un particular que vende su auto.**
- `tramite_tipo` distingue dos casos, que la columna derivada `rol_comerciante` nombra así:

| Texto original de `tramite_tipo` | Valor de `rol_comerciante` | Qué significa |
|---|---|---|
| `... A COM. HAB.` | `COMERCIANTE_COMPRA` | el comerciante recibe el auto (entra a su stock) |
| `... DE COM. HAB.` | `COMERCIANTE_VENDE` | el comerciante entrega el auto (se lo vende a un cliente) |
| cualquier otro | `SIN_COMERCIANTE` | operación común, sin comerciante habitualista |

```sql
CASE
  WHEN tramite_tipo LIKE '% A COM. HAB%'  THEN 'COMERCIANTE_COMPRA'
  WHEN tramite_tipo LIKE '% DE COM. HAB%' THEN 'COMERCIANTE_VENDE'
  ELSE 'SIN_COMERCIANTE'
END AS rol_comerciante
```

- La primera versión del campo (`a_comerciante_habitual`, con `LIKE '%COM. HAB%'`) mezclaba compras y ventas y fue reemplazada.
- Validación por tipo de titular (corrida en Databricks):

| Rol | Filas | Jurídicas | Físicas |
|---|---|---|---|
| COMERCIANTE_COMPRA | 51.357 | 92,6% | 7,4% |
| COMERCIANTE_VENDE | 41.944 | 2,7% | 97,3% |
| SIN_COMERCIANTE | 1.284.856 | 2,8% | 97,2% |

- Esto sugiere que las columnas `titular_*` describen al **nuevo titular** (inferido, no confirmado).
- Con la definición vieja (compras y ventas juntas) los comerciantes eran entre 6,5% y 7,1% de cada mes; no se recalculó con `rol_comerciante`.
- Modelos que más compraron los comerciantes en septiembre (definición vieja): Peugeot 208 (513), Corolla (373), Amarok (341), Onix (336), Cronos (329), Hilux (312).
- `tramite_tipo` tiene **25 valores distintos**. Los principales: TRANSFERENCIA IMPORTADO 41,8%, NACIONAL 33,8%, IMPORTADO C/PEDIDO 10,0%, NACIONAL C/PEDIDO 7,5%, luego las variantes de comerciante (DE COM. HAB., A COM. HAB., A COM. HAB. F17), C/EXT. DE PRENDA y SUBASTADOS / AFF / CLASICOS (115). Hay variantes con doble espacio y puntos finales distintos ("NACIONAL  DE COM. HAB. C/PEDIDO", "A COM. HAB  C/PEDIDO."), así que los `LIKE` deben tolerar espacios. `F17` y `C/PEDIDO` siguen sin interpretación.

## 8. Origen y antigüedad

- `automotor_origen`: Nacional 43,82%, Protocolo 21 41,91%, Importado 14,27%. La proporción es estable mes a mes (43,6% a 44,2% / 41,4% a 42,2% / 14,1% a 14,6%).
- **Protocolo 21 (hipótesis):** la normativa del DNRPA menciona la inscripción inicial al amparo de la Ley 21.932, A.C.E. 14, Anexo VIII, Protocolo 21 (acuerdo automotriz Argentina-Brasil). Muy probablemente son autos importados bajo ese régimen. No confirmado.
- `antiguedad_anios` es la antigüedad del auto **al momento de la transferencia**, no su edad actual. Mediana 12,6 años (p25 8,0, p75 18,3); Protocolo 21 es más nuevo (mediana 11,5), Nacional más disperso.
- Percentiles 1 y 99: Protocolo 21: 0,6 y 29,6 años | Importado: 0,4 y 45,4 | Nacional: 0,7 y 55,5. **Decisión de Male: no filtrar por percentiles**, son casos reales (clásicos, camiones).

## 9. Rankings y tendencia (primer vistazo)

- Volumen mensual (COUNT(*)): ene 153.373, feb 130.998, mar 154.254, abr 155.028, may 144.225, jun 155.790, jul 157.646, ago 156.072, sep 170.771 (+9,4% vs agosto).
- Ranking de marcas idéntico todos los meses: Volkswagen, Ford, Renault, Chevrolet, Fiat, Toyota, Peugeot, Citroën, Mercedes Benz, Nissan. Volkswagen lidera con 17,3% del total (Male sospecha de la Amarok).
- Marcas: 7 marcas acumulan 83,4% y 15 marcas 94,5%. Detalle de variantes en el documento de marcas.
- Provincias: Buenos Aires 36,3%, Córdoba 12,2%, Santa Fe 8,9%, CABA 8,8%, Mendoza 5,5%. Proporcional a la población según Male.
- Tipo de persona: 93,87% física, 6,13% jurídica.
- Núcleo estable de modelos más transferidos en septiembre: Gol (1), Hilux (2), Amarok (3), Corolla (4, salvo abril), Peugeot 208 (4 a 6). Entre las posiciones 5 y 8 se alternan 208, Fiesta, EcoSport y Clio.
- Tendencia primeros 3 meses vs últimos 3 (con la medida vieja `SUM(peso)`): Gol +9,7%, Hilux +5,3%, Amarok +14,2%, Corolla +13,8%, 208 +13,3%, Ranger +14,9%, Kangoo +12,9%. Todos suben, en parte por el efecto de septiembre. Para medir tendencia hay que usar la **cuota del modelo sobre el total del mes**. Hay que repetirla con `COUNT(*)`.
- Calendario: casi no hay trámites en fin de semana (domingo 40, sábado 1.926). Los días hábiles se reparten parejo (miércoles el más alto). Por día del mes no hay un patrón claro (picos aislados los días 6, 13, 20 y 27, probablemente días de semana). Male: descartar.
- `modelo_base` (primera palabra del modelo) es una aproximación: junta variantes pero parte modelos de dos palabras y une Corolla con Corolla Cross.
- Con un solo año (9 meses), el análisis de tendencia muestra una dirección, no una proyección.

## 10. Rangos y valores imposibles

- `automotor_anio_modelo`: mínimo 20, máximo 2720; 726 con año anterior a 1950; 3 posteriores al trámite + 1; 7.078 vacíos. Total de filas con año de modelo inválido (vacío o fuera de rango): 7.233 (0,52%).
- Edad de titulares físicos (1.293.661 filas): mínimo 0, máximo 126, promedio 42,5, mediana 41. Con límites de 18 a 110: 469 filas fuera de rango (0,03%).
- `titular_anio_nacimiento` en personas jurídicas (84.496 filas): va de 1900 a 9999 (incluye valores imposibles mayores a 2026). No tiene significado para jurídicas.
- Inscripción posterior al trámite: 0 filas. Fecha de inscripción inválida: 8 (las vacías).

## 11. Decisiones para Silver

| Tema | Regla en Silver |
|---|---|
| `No aplica` en género y país (jurídicas) | Mantener el valor `No aplica`. |
| Tipo de vehículo escrito de dos formas | Normalizar (`PTAS` a `PUERTAS`, `PICK UP` a `PICK-UP`) y agregar `categoria_vehiculo`. |
| Marca con códigos distintos | Agrupar por descripción, no por código. El código no es un ID confiable. |
| Titulares con porcentaje < 100 | Conservar filas, `COUNT(*)` como medida, bandera `es_transferencia_parcial`. |
| Duplicados exactos | No borrar (son flotas de jurídicas). Solo contar `filas_identicas`. |
| `titular_anio_nacimiento` en jurídicas | NULL cuando `titular_tipo_persona` = 'Jurídica'. |
| Año modelo fuera de rango (por ejemplo mayor al año del trámite + 1) | Marcar con flag en `dq_problemas`; Male propuso un valor centinela como 9999, se prefirió NULL en la columna derivada más el flag. |
| Edad de titular físico fuera de 18 a 110 | NULL en `edad_titular` y flag (469 filas). |
| Año modelo vacío (7.078) | Dejar como está (NULL): la fila aporta información en otras columnas. |
| Percentiles de antigüedad | No filtrar. |
| Comerciantes | Usar `rol_comerciante`, no el booleano anterior. |
