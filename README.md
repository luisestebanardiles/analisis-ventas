Análisis y limpieza de datos con Pandas

Autor: Luis Esteban Ardiles Rodriguez
Descripción:
Proyecto de limpieza y análisis de datos utilizando Python y la librería pandas.
El objetivo fue identificar, corregir y documentar problemas comunes en bases de datos relacionales (clientes, ventas, productos y detalle_ventas) aplicando buenas prácticas de limpieza, consistencia y análisis exploratorio.

🧠 Objetivos del proyecto

- Diagnosticar la estructura y calidad de las bases de datos originales.

- Detectar valores nulos, duplicados, inconsistentes y atípicos.

- Corregir tipos de datos, valores mal categorizados y registros erróneos.

- Unificar información relacionada entre diferentes tablas.

- Generar datasets limpios y listos para análisis o visualización.

- Documentar el proceso y las decisiones tomadas.

Tablas incluidas

- clientes.csv: información de clientes, fechas de alta y datos de contacto.

- productos.csv: listado de productos y sus categorías.

- ventas.csv: detalle general de cada venta (cliente, medio de pago, fecha).

- detalle_ventas.csv: productos por venta con cantidad, precios e importes.

Principales tareas de limpieza realizadas

- Conversión de tipos de datos (por ejemplo, fechas a datetime, precios a float).

- Reasignación de categorías incorrectas (ej.: Pan lactal blanco → Alimentos).

- Eliminación de duplicados y combinación de filas con mismo producto y venta.

- Detección y corrección de valores nulos e importes incoherentes.

- Normalización de índices y verificación de integridad relacional entre tablas.

- Detección de outliers mediante IQR y revisión de dispersión estadística

Resultados y aprendizajes

- Se obtuvieron datasets coherentes y estructurados, sin nulos ni duplicados.

- Los valores atípicos fueron verificados y descartados o justificados según el caso.

- Se mejoró la consistencia de categorías y tipos de datos.

- Se documentó cada decisión, facilitando la trazabilidad del proceso.

- El proyecto sirve como base para futuros análisis o dashboards (por ejemplo, en Power BI).


Cómo ejecutar

Clonar este repositorio:

git clone https://github.com/estebanardiles/analisis-limpieza-datos.git


Instalar dependencias:

pip install pandas numpy jupyter


Abrir el notebook:

jupyter notebook notebook/analisis_limpieza.ipynb

Ejecutar las celdas en orden para reproducir el proceso.

Licencia

Este proyecto está disponible bajo la licencia MIT.
Podés usarlo, modificarlo y compartirlo libremente, mencionando la autoría original.

Contacto

Luis Esteban Ardiles Rodriguez

luisesetebanardilesrodriguez@gmail.com

https://www.linkedin.com/in/esteban-ardiles/