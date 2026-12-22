# Proyecto Power BI

El proyecto `Evolucion_precios_mediamarkt.pbip` contiene el informe y el modelo semántico en formato PBIP/TMDL.

## Organización de Power Query

Las consultas se agrupan por responsabilidad. Los grupos solo ordenan el editor; no alteran la carga ni el resultado del modelo.

| Grupo | Consulta | Responsabilidad |
|---|---|---|
| `Parámetros` | `pRutaHistorico` | URL raw del CSV histórico en GitHub. Cambiar si se modifica el propietario, repositorio, rama o ubicación del archivo. |
| `01 - Origen` | `src_HistoricoCSV` | Lectura del CSV UTF-8 con comillas y separador configurados; no aplica reglas de negocio. |
| `02 - Preparación` | `stg_HistoricoPrecios` | Promoción de encabezados, selección del esquema esperado, asignación de tipos y eliminación de filas sin fecha o identificador. |
| `03 - Modelo - Dimensiones` | `DimFecha`, `DimProducto` | Calendario continuo y catálogo con atributos de la observación más reciente de cada producto. |
| `03 - Modelo - Hechos` | `FactPrecios` | Métricas de precio y valoración al grano de producto y fecha. |
| `99 - Control` | `ctl_DuplicadosFechaProducto` | Muestra las claves de fecha y producto con más de una fila; el resultado esperado es una consulta vacía. |

Los nombres de los pasos de Power Query están en español y describen la operación realizada. Los comentarios del código M documentan las decisiones que conviene tener presentes.

## Modelo dimensional

`FactPrecios` contiene una fila por `Fecha` y `IdProducto`. `DimProducto` contiene una fila por `IdProducto`, utilizando los atributos de la última captura para representar el catálogo actual. `DimFecha` contiene todos los días entre la fecha mínima y máxima presentes en staging, sin huecos.

Las relaciones activas son de uno a muchos, con filtro en una sola dirección: `DimFecha[Fecha]` y `DimProducto[IdProducto]` filtran `FactPrecios`. `ctl_DuplicadosFechaProducto` comprueba la unicidad de la combinación `fecha` + `id_producto` sin eliminar duplicados silenciosamente.

`DescuentoPct` conserva la unidad del origen: puntos porcentuales (por ejemplo, `20.0` significa 20 %). Para mostrarlo como porcentaje DAX, las medidas deberán dividir el valor entre 100 antes de aplicar formato porcentual.

### Reglas de preparación

- `id_producto` se trata como texto porque identifica al producto y no se usa para cálculos.
- Las columnas numéricas se convierten con cultura `en-US`, acorde al formato decimal del CSV (`799.0`).
- Se selecciona explícitamente el esquema esperado. Si el CSV pierde o renombra una columna, la actualización falla de forma visible en lugar de ocultar el cambio.
- Se descartan únicamente filas sin `fecha` o `id_producto`; una valoración o precio original vacío puede ser válido.
- Las consultas de origen, staging y control se mantienen como expresiones compartidas y no se cargan como tablas de negocio. Las dimensiones y la tabla de hechos sí se cargan y referencian `stg_HistoricoPrecios`.

## Actualización

El origen usa `Web.Contents` y la URL raw del CSV en GitHub, por lo que el PBIP ya no contiene una ruta de usuario de Windows. La lectura anónima requiere que el repositorio sea público. Si cambian el propietario, repositorio, rama o ubicación del CSV, actualiza `pRutaHistorico` desde **Transformar datos > Administrar parámetros**.

Los archivos temporales de Power BI dentro de `.pbi/` se excluyen de Git mediante el `.gitignore` del repositorio.
