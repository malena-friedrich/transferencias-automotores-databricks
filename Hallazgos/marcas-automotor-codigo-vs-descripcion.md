# Hallazgo: la marca del automotor no se puede unificar por código

**Tabla:** `bootcamp.bronze.transferencias_autos_bronze` (1.378.157 filas, 9 CSV de 2026)
**Fecha:** 2026-11-19
**Estado:** hallazgo de EDA, la regla de Silver todavía es un borrador (no se probó en Databricks)

## Consulta que lo originó

```sql
SELECT
  automotor_marca_descripcion,
  COUNT(DISTINCT automotor_marca_codigo) AS codigos_distintos,
  COLLECT_SET(automotor_marca_codigo)    AS codigos,
  COLLECT_SET(automotor_origen)          AS origenes
FROM bootcamp.bronze.transferencias_autos_bronze
GROUP BY automotor_marca_descripcion
HAVING COUNT(DISTINCT automotor_marca_codigo) > 1
ORDER BY codigos_distintos DESC;
```

Devolvió **325 descripciones de marca** con más de un código.

## Hallazgo 1: `automotor_marca_codigo` no sirve como ID

- Una misma marca tiene decenas de códigos: FORD 92, CHEVROLET 78, RENAULT 76, MERCEDES BENZ 63, VOLKSWAGEN 62, FIAT 61, PEUGEOT 58, TOYOTA 36.
- **Se descartó la hipótesis de "un código por marca y origen".** Antes se había visto en la muestra que Toyota tenía 68 (nacional) y 130 (importado), pero en el dataset completo el mismo origen trae muchos códigos distintos para la misma marca, y casi todas las marcas aparecen con los tres orígenes a la vez.
- Muchos códigos parecen valores de relleno, no identificadores: `99`, `999`, `00`, `000`, `0`, `NON`, `NO`, `ON`, `NOS`, `SIN`, `XX`, `Z`, `.0`, `1.0`, `'0`.
- Hay códigos que mezclan letras y números (`9R`, `1T`, `7K`, `A38`), y números con y sin cero a la izquierda (`3` y `03`, `19` y `019`).
- **Decisión:** no usar `automotor_marca_codigo` para agrupar ni como clave. La marca se trabaja desde la descripción.

## Hallazgo 2: la descripción tampoco está limpia

Tiene tres tipos de problemas.

**a) Errores de tipeo y variantes de la misma marca**

| Marca | Variantes vistas |
|---|---|
| VOLKSWAGEN | VW, VOLSKWAGEN, VOLKWAGEN, WOLKSWAGEN, V0LKSWAGEN (con cero), VOLSWAGEN, VOKSWAGEN, VOLKSWAEN, VOLKAWAGEN, VOLKSVAGEN, VOLKSAWGEN, VOLKSWAGWEN, `VOLKSWAGEN.` (con punto) |
| MERCEDES BENZ | M.BENZ, M. BENZ, MERCEDES-BENZ, MERCEDEZ BENZ, MERCEDEZ-BENZ, MERCEDS BENZ |
| RENAULT | RENUALT, RENAUL, RANAULT, RENAULT ARGENTINA S. A. |
| PEUGEOT | PUEGEOT |
| CHEVROLET | CHEVROELT, CEHVROLET, `-024- CHEVROLET` |
| TOYOTA | TOYOYA, `TOYOTA (030)` |
| CITROEN | CITRÖEN (con diéresis) |
| BMW | B.M.W. |

**b) El modelo o la versión está dentro de la marca**
`FORD A`, `FORD FALCON`, `FORD MUSTANG`, `DODGE POLARA`, `DODGE GTX`, `DODGE CORONADO`, `VALIANT IV`, `SUZUKI SWIFT SEDAN GLX`, `SUZUKI VITARA`, `JEEP GLADIATOR`, `LAND ROVER SANTANA`. Confirma la sospecha: la marca es la primera parte (FORD, DODGE, etc.) y lo que sigue es el modelo.

**c) Familia IKA y otros casos donde la primera palabra no alcanza**
`IKA`, `I.K.A.`, `JEEP IKA`, `IKA JEEP`, `JEEP-IKA`, `JEEP I.K.A.`, `IKA RENAULT`, `IKA-RENAULT`, `IKA TORINO`, `TORINO`, `ESTANCIERA IKA`, `BAQUEANO IKA`, `RAMBLER IKA`. Es la misma empresa en distinto orden y con distintos modelos: decidir a qué marca se asignan.
Otros casos: `GMC`, `G.M.C.`, `GMC CHEVETTE`, `GENERAL MOTORS`; `PRATI`, `PRATTI`, `PRATI FRUEHAUF`, `FRUEHAUF`; `A.F.F.`, `AFF`; `F.H.`, `FH`; `C.M.`, `CM`, `C M`; `DEUTZ`, `DEUTZ-AGRALE`, `DEUTZ AGRALE`; `CHRYSLER DODGE`, `CHRYSLER-DODGE`; `AUTOLATINA ARGENTINA S.A.` (empresa conjunta Ford y VW: ambigua).

**d) Valores que significan "sin dato"**
`SIN ESPECIFICACION`, `SIN MARCA`, `NO CONSTA`, `NO POSEE`, `-`, `MARCA   INVALIDA` (con espacios de más), `ARMADO FUERA DE FABRICA`, `REARMADO`, `SEDAN 4 PUERTAS`.

## Limitación importante de esta lista

La consulta solo muestra descripciones con **más de un código**. Una variante con tipeo raro que tenga un solo código no aparece. Para tener el inventario completo hay que listar todas las descripciones con su cantidad de filas y el porcentaje acumulado (ver próximos pasos).

## Regla candidata para Silver (borrador, sin probar)

Usar un `CASE` ordenado de lo más específico a lo más general, sobre la descripción normalizada. Sin tabla auxiliar.

Primero normalizar: mayúsculas, sacar la diéresis, cambiar puntos y guiones por espacio y colapsar espacios.

```sql
-- m = descripción normalizada
TRIM(REGEXP_REPLACE(REGEXP_REPLACE(UPPER(TRANSLATE(automotor_marca_descripcion, 'Ö', 'O')),
     '[.-]', ' '), '[ ]+', ' ')) AS m
```

Después el `CASE` (ejemplo parcial, a completar con el inventario):

```sql
CASE
  WHEN m = '' OR m IN ('SIN ESPECIFICACION','SIN MARCA','NO CONSTA','NO POSEE')
       OR m LIKE 'MARCA%INVALIDA'                              THEN NULL
  WHEN m LIKE 'FORD%'                                          THEN 'FORD'
  WHEN m LIKE 'VOLKSWAGEN%' OR m IN ('VW','VOLSKWAGEN','VOLKWAGEN','WOLKSWAGEN','V0LKSWAGEN',
       'VOLSWAGEN','VOKSWAGEN','VOLKSWAEN','VOLKAWAGEN','VOLKSVAGEN','VOLKSAWGEN','VOLKSWAGWEN')
                                                               THEN 'VOLKSWAGEN'
  WHEN m LIKE 'MERCED%' OR m = 'M BENZ'                        THEN 'MERCEDES BENZ'
  WHEN m LIKE 'CHEVROLET%' OR m LIKE '%CHEVROLET'
       OR m IN ('CHEVROELT','CEHVROLET')                       THEN 'CHEVROLET'
  WHEN m LIKE 'RENAULT%' OR m IN ('RENUALT','RENAUL','RANAULT') THEN 'RENAULT'
  WHEN m IN ('PEUGEOT','PUEGEOT')                              THEN 'PEUGEOT'
  WHEN m LIKE 'TOYOTA%' OR m = 'TOYOYA'                        THEN 'TOYOTA'
  WHEN m IN ('BMW','B M W')                                    THEN 'BMW'
  ELSE m
END AS marca_normalizada
```

Decisiones pendientes: familia IKA, GMC / GENERAL MOTORS / GMC CHEVETTE, AUTOLATINA, carrocerías (PRATI, FRUEHAUF, etc.).

## Próximos pasos

1. Listar todas las descripciones de marca con su cantidad de filas y el porcentaje acumulado, para saber cuántas marcas cubren el 95-99% de las transferencias. Probablemente alcance con mapear las ~40 más frecuentes y dejar el resto con la descripción normalizada.
2. Medir cuántas filas afectan las variantes con error de tipeo (probablemente muy pocas).
3. Probar el `CASE` en una vista y comparar el conteo de marcas antes y después.
4. Revisar de la misma forma `automotor_modelo_descripcion` y `automotor_modelo_codigo`, que probablemente tengan el mismo problema.
