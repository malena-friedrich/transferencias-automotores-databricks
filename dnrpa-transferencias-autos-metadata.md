# Diccionario de datos: Transferencias de automotores (DNRPA)

**Fuente:** Dirección Nacional de los Registros Nacionales de la Propiedad del Automotor y de Créditos Prendarios (DNRPA)
**Portal:** datos.gob.ar — Datos abiertos del Gobierno de Argentina
**Dataset:** "Transferencias de automotores"
**Período utilizado:** enero a septiembre de 2026 (202601 a 202609)
**Formato:** un CSV por mes (`dnrpa-transferencias-autos-AAAAMM.csv`), 25 columnas

## Granularidad

Cada fila representa **un trámite de transferencia de un automotor con los datos de su primer titular**. No es una fila por titular: si hay copropiedad, el dataset solo registra al primer titular del trámite.

Esto fue confirmado con el diccionario oficial del dataset publicado en datos.gob.ar.

## Columnas

| # | Columna | Tipo original | Descripción |
|---|---|---|---|
| 1 | `tramite_tipo` | texto | Tipo de trámite. Combina el tipo de solicitud (08, 17, etc.) con el origen del vehículo y, opcionalmente, si involucra un comerciante habitualista. Ejemplos: `TRANSFERENCIA IMPORTADO`, `TRANSFERENCIA NACIONAL A COM. HAB.`, `TRANSFERENCIA NACIONAL DE COM. HAB. F17`. |
| 2 | `tramite_fecha` | texto (fecha) | Fecha del trámite de transferencia, formato `yyyy-MM-dd`. |
| 3 | `fecha_inscripcion_inicial` | texto (fecha) | Fecha de la primera inscripción del vehículo en el registro (su "nacimiento" registral), formato `yyyy-MM-dd`. Permite calcular la antigüedad del vehículo al momento de la transferencia. 8 filas con valor vacío (espacios). |
| 4 | `automotor_origen` | texto | Origen del vehículo. Valores: `Nacional`, `Importado`, `Protocolo 21`. |
| 5 | `automotor_anio_modelo` | texto (entero) | Año del modelo del vehículo. 7.078 vacíos. Puede contener valores fuera de rango (mínimo 20, máximo 2720 en los datos). |
| 6 | `automotor_tipo_codigo` | texto | Código del tipo de vehículo. No es un ID confiable. 31.613 vacíos. |
| 7 | `automotor_tipo_descripcion` | texto | Descripción del tipo de vehículo. Ejemplos: `SEDAN 5 PUERTAS`, `PICK-UP`, `RURAL 5 PUERTAS`, `UTILITARIO`. Tiene variantes de escritura (`PTAS`/`PUERTAS`, `PICK UP`/`PICK-UP`). |
| 8 | `automotor_marca_codigo` | texto | Código de la marca. **No sirve como identificador**: una misma marca tiene decenas de códigos distintos (Ford: 92, Chevrolet: 78, etc.). 10.833 vacíos. |
| 9 | `automotor_marca_descripcion` | texto | Descripción de la marca. Tiene errores de tipeo y variantes (ver `hallazgos/marcas-automotor-codigo-vs-descripcion.md`). 0 vacíos. |
| 10 | `automotor_modelo_codigo` | texto | Código del modelo. Mismo problema que el código de marca. 17.866 vacíos. |
| 11 | `automotor_modelo_descripcion` | texto | Descripción del modelo del vehículo. 0 vacíos. |
| 12 | `automotor_uso_codigo` | texto | Código de uso del automotor. 68 vacíos. |
| 13 | `automotor_uso_descripcion` | texto | Descripción del uso. Valores: `Privado` (99,42%), `Público`, `Oficial`, `No declarado`. 73 vacíos. |
| 14 | `titular_tipo_persona` | texto | Tipo de persona del titular. Valores: `Física` (93,87%), `Jurídica` (6,13%), `No identificada`. |
| 15 | `titular_domicilio_localidad` | texto | Localidad del domicilio del titular. 33 vacíos. |
| 16 | `titular_domicilio_provincia` | texto | Provincia del domicilio del titular. |
| 17 | `titular_genero` | texto | Género del titular. Valores: `Masculino`, `Femenino`, `No aplica` (personas jurídicas), `No identificado`. |
| 18 | `titular_anio_nacimiento` | texto (entero) | Año de nacimiento del titular. Para personas jurídicas no tiene significado (valores de 1900 a 9999). 55 vacíos. |
| 19 | `titular_pais_nacimiento` | texto | País de nacimiento del titular. `No aplica` para personas jurídicas. |
| 20 | `titular_pais_nacimiento_id` | texto | ID del país de nacimiento. 84.811 vacíos (315 más que las personas jurídicas; pendiente de analizar). |
| 21 | `titular_porcentaje_titularidad` | texto (decimal) | Porcentaje de titularidad adquirido. 100 en el 95,1% de los casos. Valores menores indican copropiedad (el primer titular no adquirió el 100%). |
| 22 | `registro_seccional_codigo` | texto | Código del registro seccional donde se realizó el trámite. |
| 23 | `registro_seccional_descripcion` | texto | Nombre del registro seccional. 22.065 vacíos (mismo conteo que la provincia). |
| 24 | `registro_seccional_provincia` | texto | Provincia del registro seccional. 22.065 vacíos. |
| 25 | `tramite_tipo_codigo` | texto | Código del tipo de solicitud (08, 17, etc.). |

## Valores especiales

| Valor | Dónde aparece | Significado |
|---|---|---|
| `No aplica` | `titular_genero`, `titular_pais_nacimiento` | Persona jurídica: el género y el país de nacimiento no corresponden. |
| `No identificada` | `titular_tipo_persona` | Tipo de persona no determinado. |
| `No identificado` | `titular_genero` | Género no determinado. |
| `Protocolo 21` | `automotor_origen` | Vehículo inscripto bajo el acuerdo automotriz Argentina-Brasil (Ley 21.932, A.C.E. 14, Anexo VIII). Arancel nacional pero con certificado de importación. |

## Notas

- El dataset **no incluye patente ni ID de trámite**, por lo que no hay una clave natural para identificar unívocamente cada transferencia.
- Las columnas `titular_*` corresponden al **primer titular** del trámite, no a todos los titulares. Confirmado con el diccionario oficial.
- Una copropiedad no genera filas extra: solo se registra al primer titular con su porcentaje.
