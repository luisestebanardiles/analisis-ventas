# Documentación del desafío: limpieza y análisis de bases de datos

## 1. Descripción general
Proyecto orientado a practicar limpieza de datos con libreria pandas.

Objetivo:
 Usar la libreria pandas para identificar y corregir errores típicos en datasets (tipos incorrectos, valores nulos, duplicados, outliers, entradas mal escritas) para obtener datasets limpios listos para análisis.

## 2. Fuentes de datos
Archivos CSV originales usados:
- `clientes99.csv` — datos de clientes.
- `productos99.csv` — catálogo de productos.
- `ventas99.csv` — cabecera de ventas (se leyó con `sep=';'`).
- `detalle_ventas99.csv` — detalle por línea de venta.
- Se almacenaron en los dataframes: clientes, productos, ventas y detalle respectivamente

## 3. Proceso de limpieza y transformación
Pasos aplicados por tabla y decisiones justificadas.

3.1. Clientes
- Inspección y analisis de nulos, duplicados, inconsistencias, valores atipicos con el metodo IQR, datos incorrectos.
- Creación de copia (`clientes_limpio = clientes.copy()`) antes de modificar para preservar original.
- Problema: `fecha_alta` mal tipada / con nulos. Decisión: convertir a datetime con `pd.to_datetime(..., errors='coerce')`. Luego, la columna se eliminó porque todos los datos eran incorrectos y no era relevante para el análisis actual.
- Lo exporto a un archivo csv con los datos limpios


3.2. Productos
- Creación de copia (`productos_limpio = productos.copy()`) antes de modificar para preservar original.
- Inspección y analisis de nulos, duplicados, inconsistencias, valores atipicos con el metodo IQR, datos incorrectos.
- Detección y unificación de duplicados por `nombre_producto` mediante `drop_duplicates(..., keep='first')`, manteniendo la primera aparicion de cada producto y eliminando sus duplicados.
- Categorizo los productos que no tienen categorias, en el caso de no encajar en ninguna categoria lo agrego en una categoria nueva
- Valores nulos en `precio_unitario` rellenados inicialmente con 0.0; después sustituidos por la mediana de la categoría y, si es necesario, por la mediana general. Decisión: mediana para evitar sesgo por valores extremos.
- Precios negativos convertidos a valor absoluto (`abs()`).
- Eliminación de productos claramente erróneos (ej. "Producto Fantasma") filtrando por nombre.
- Reset de índice tras eliminar filas.
- Lo exporto a un archivo csv con los datos limpios

3.3. Ventas
- Lectura con `sep=';'` por formato del CSV.
- Creación de copia (`ventas_limpio = ventas.copy()`) antes de modificar para preservar original.
- Inspección de nulos, duplicados, inconsistencias, valores atipicos con el metodo IQR, datos incorrectos.
- Problema: `fecha` mal tipada. La columna se eliminó porque todos los datos eran incorrectos.
- Normalización de valores en `medio_pago` con `.replace({})` para unificar variantes.
- Lo exporto a un archivo csv con los datos limpios

3.4. Detalle de ventas
- Creación de copia (`detalle_limpio = detalle.copy()`) antes de modificar para preservar original.
- Inspección de nulos, duplicados, inconsistencias, valores atipicos con el metodo IQR, datos incorrectos.
- Conversión de columnas numéricas con `pd.to_numeric(..., errors='coerce')` para transformar errores a NaN.
- Conversión posterior de `id_venta`, `id_producto`, `cantidad` a tipos enteros compatibles (`Int64`).
- Eliminación de filas con ids nulos: `dropna(subset=['id_venta', 'id_producto'], how='any')`.
- Eliminación de filas con `nombre_producto` mal cargado y entradas tipo "producto inexistente" usando búsqueda insensible a mayúsculas/espacios.
- Relleno de valores calculables:
  - `importe` = `cantidad * precio_unitario` cuando `importe` es nulo.
  - `precio_unitario` = `importe / cantidad` cuando `precio` es nulo.
  - `cantidad` = `importe / precio_unitario` cuando `cantidad` es nulo.
  (Operaciones aplicadas con cuidado para evitar division por cero y NaN.)
- Conversion de `cantidad`,`precio_unitario` e `importe` negativos convertidos a valor absoluto (`abs()`).
- Eliminación de registros con `cantidad == 0` (considerado erróneo en este contexto).
- Filtrado de precios extremos elimininé los productos que tenian un precio exageradamente alto y que su nombre ademas daba a entender que era un producto a no tener en cuenta.
- Unificación de líneas duplicadas dentro de la misma venta:
  - Agrupamiento por `id_venta`, `id_producto`, `nombre_producto` y suma de `cantidad` e `importe`, manteniendo primer `precio_unitario` para que no haya dos lineas con el mismo producto, ya que cuando sucede esto debe sumarse la cantidad y unificar las lineas.
- Cómputos de consistencia: comprobación que `importe == cantidad * precio_unitario` y recalculo sistemático de `importe` para asegurar coherencia.
- Cambio de tipo de dato Float64 a float64 para unificar con el otro tipo de dato
- Reset de índices.
- Lo exporto a un archivo csv con los datos limpios

3.5. Robustez y precauciones
- Uso de `.copy()` para no mutar originales.
- Manejo de errores en conversiones con `errors='coerce'`.
- Uso de boolean masks y `.reset_index(drop=True)` tras filtrados.
- Empleo de patrones regex para eliminar variantes textuales.

## 4. Análisis realizados y conclusiones principales
- Duplicados: se redujo el dataset de detalle agrupando líneas repetidas por venta-producto.
- Nulos: transformaciones y cálculos recuperaron la mayoría de valores calculables; los registros sin ids o sin referencia se eliminaron.
- Outliers: detección vía método IQR y reglas de negocio para filtrar errores extremos.
- Coherencia: se forzó la relación matemática importe = cantidad * precio_unitario para garantizar integridad.
- Conclusión: dataset limpiado y consistente, adecuado para análisis.

## 5. Cómo ejecutar el proyecto (dependencias y orden)
Dependencias mínimas:
- Python 3.8+ recomendado
- pandas (>=1.1)
- jupyterlab / notebook (opcional para ejecutar el notebook)

Instalación rápida:
- pip install pandas jupyterlab

Orden de ejecución:
1. Abrir `main.ipynb` en Jupyter / VS Code.
2. Ejecutar las celdas en orden secuencial (las transformaciones dependen de pasos previos).
3. Verificar outputs y archivos generados en la carpeta del notebook.

Notas:
- Si se prefiere ejecutar en script, convertir las celdas del notebook a .py y ejecutar secuencialmente.
- Mantener copias originales de los CSV por si se requiere volver a empezar.

## 6. Archivos generados
- Datasets limpios (exportados por el notebook):
Estan dentro de la carpeta dataset_limpios
  - `clientes_limpio.csv`
  - `productos_limpio.csv`
  - `ventas_limpio.csv`
  - `detalle_limpio.csv`
- Notebooks / scripts:
  - `main.ipynb` (notebook principal con todo el proceso)
  - `documentacion_desafio.md` (este documento)
- Archivos originales:
  - `clientes99.csv`, `productos99.csv`, `ventas99.csv`, `detalle_ventas99.csv`

## 7. Reflexión final / conclusiones generales
- La limpieza de datos requiere combinación de reglas automáticas y decisiones de negocio (qué eliminar vs imputar).  
- Registrar las decisiones (aquí documentadas) es clave para reproducibilidad y explicabilidad.  
- Recomendaciones: mantener un pipeline reproducible (scripts/funciones), versionar datasets limpios y documentar cambios por lote/fecha.
- Con ayuda de copilot puse todos los dataset en sus respectivas carpetas y cambie el main para que esten bien referenciados con su nueva ruta

