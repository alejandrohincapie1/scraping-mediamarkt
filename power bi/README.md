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

`IdProducto` es la clave natural del origen y se almacena como entero de 64 bits en staging, dimensión y hechos. La revisión del CSV actual encontró 30.029 filas, todos los identificadores compuestos por dígitos, sin ceros iniciales y con valor máximo 192.007.340. Se configura como **No resumir**. No se añade clave subrogada porque hay un único origen y no se requiere mantener versiones históricas de los atributos del producto.

Las relaciones activas son de uno a muchos, con filtro en una sola dirección: `DimFecha[Fecha]` y `DimProducto[IdProducto]` filtran `FactPrecios`. `ctl_DuplicadosFechaProducto` comprueba la unicidad de la combinación `fecha` + `id_producto` sin eliminar duplicados silenciosamente.

`DescuentoPct` conserva la unidad del origen: puntos porcentuales (por ejemplo, `20.0` significa 20 %). La medida `Descuento medio %` divide el promedio entre 100 antes de aplicar formato porcentual.

## Medidas DAX iniciales

Las medidas están centralizadas en la tabla `Medidas` y agrupadas en carpetas de visualización:

Las expresiones DAX siguen el estilo de [DAX Formatter de SQLBI](https://www.daxformatter.com/): espacio antes de paréntesis, argumentos multilínea cuando una función recibe varios argumentos e indentación consistente. En TMDL, la declaración de cada medida conserva `=` como exige la sintaxis del modelo; el formato SQLBI se aplica a la expresión DAX.

| Medida | Definición y formato |
|---|---|
| `Precio medio` | Media aritmética de `Precio`; moneda EUR con dos decimales. |
| `Precio mínimo` | Precio menor dentro de los filtros actuales; moneda EUR con dos decimales. No representa necesariamente el precio vigente. |
| `Precio mediano` | Mediana de `Precio`; moneda EUR con dos decimales. |
| `Descuento medio %` | Promedio de `DescuentoPct` dividido entre 100; porcentaje con un decimal. |
| `Productos observados` | Conteo distinto de `IdProducto`; entero. |
| `Capturas de producto` | Filas de `FactPrecios` dentro del contexto actual; entero. |
| `Última fecha de captura` | Fecha máxima de `FactPrecios[Fecha]` en el contexto actual; fecha corta. |

Todas las medidas responden al contexto de filtros del informe. `Productos observados` cuenta identificadores distintos dentro de ese contexto; al filtrar varios días, un mismo producto cuenta una sola vez.

### Reglas de preparación

- `id_producto` se convierte a entero de 64 bits porque el origen actual contiene identificadores numéricos sin ceros iniciales; se mantiene como clave, no como medida.
- Las columnas numéricas se convierten con cultura `en-US`, acorde al formato decimal del CSV (`799.0`).
- Se selecciona explícitamente el esquema esperado. Si el CSV pierde o renombra una columna, la actualización falla de forma visible en lugar de ocultar el cambio.
- Se descartan únicamente filas sin `fecha` o `id_producto`; una valoración o precio original vacío puede ser válido.
- Las consultas de origen, staging y control se mantienen como expresiones compartidas y no se cargan como tablas de negocio. Las dimensiones y la tabla de hechos sí se cargan y referencian `stg_HistoricoPrecios`.

## Actualización

El origen usa `Web.Contents` y la URL raw del CSV en GitHub, por lo que el PBIP ya no contiene una ruta de usuario de Windows. La lectura anónima requiere que el repositorio sea público. Si cambian el propietario, repositorio, rama o ubicación del CSV, actualiza `pRutaHistorico` desde **Transformar datos > Administrar parámetros**.

Los archivos temporales de Power BI dentro de `.pbi/` se excluyen de Git mediante el `.gitignore` del repositorio.
