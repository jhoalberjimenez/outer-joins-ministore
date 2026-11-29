# MiniStore — Análisis de Inventario y Ventas con Outer JOINs

Práctica de auditoría de calidad de datos en SQL utilizando `LEFT JOIN`, `RIGHT JOIN` y `FULL OUTER JOIN` sobre el esquema relacional de **MiniStore** (`productos` y `ventas`).

## Estructura del repositorio

* `schema.sql`: Creación de tablas (`productos` y `ventas`) y carga de datos de prueba.
* `soluciones.sql`: Consultas SQL que responden a las tres preguntas de negocio mediante uniones externas.
* `README.md`: Documentación y análisis técnico de los resultados obtenidos.

---

## Preguntas de análisis

### 1. ¿Por qué usaste `LEFT JOIN` para la Consulta 1 y no `INNER JOIN`? ¿Qué se perdería si usaras `INNER JOIN`?
Se usa **`LEFT JOIN`** porque el objetivo es conservar **todos los registros de la tabla de la izquierda (`productos`)**, independientemente de si tienen ventas asociadas o no. Al combinarlo con `WHERE v.venta_id IS NULL`, podemos aislar los artículos del catálogo que nunca tuvieron movimiento.

Si usáramos **`INNER JOIN`**, solo se devolverían las filas donde `productos.producto_id` coincida con `ventas.producto_id`. Se perderían por completo los productos sin ventas —en este dataset, el **ID 108 (`Hub USB-C 7p`)** y el **ID 109 (`Parlante Bluetooth`)**—, por lo que sería imposible detectar qué artículos del catálogo no están rotando.

### 2. ¿Por qué usaste `RIGHT JOIN` para la Consulta 2? ¿Qué tabla está a la izquierda y cuál a la derecha en tu consulta?
En la consulta, **`productos` (`p`) está a la izquierda** (en el `FROM`) y **`ventas` (`v`) está a la derecha** (en el `RIGHT JOIN`).

Se usa **`RIGHT JOIN`** porque el foco está en auditar **todas las transacciones de la tabla de la derecha (`ventas`)**, conservando incluso aquellas cuyo `producto_id` no exista en el catálogo de la izquierda. Luego, con `WHERE p.producto_id IS NULL`, filtramos solo los registros de venta que no tienen un producto válido asociado.

### 3. ¿Qué representan los valores `NULL` en cada resultado? Explicá con un ejemplo concreto de los datos qué significa que `venta_id` sea `NULL` en la Consulta 1 y que `producto_id` de `productos` sea `NULL` en la Consulta 2.
En un `OUTER JOIN`, un **`NULL`** no es un error de la consulta, sino la señal de que **no hubo coincidencia** entre ambas tablas para esa fila:

* **`venta_id` en `NULL` (Consulta 1):** significa que el producto existe en el catálogo, pero no aparece en ninguna fila de `ventas`. Por ejemplo, en la fila del producto **108 (`Hub USB-C 7p`)**, `venta_id` aparece en `NULL`, lo que indica que ese accesorio nunca se vendió.
* **`producto_id` de `productos` en `NULL` (Consulta 2):** significa que existe una venta registrada con un `producto_id` que no está dado de alta en `productos`. Por ejemplo, en la **venta 10** (`producto_id = 999`, `cliente_id = 205`, fecha `2024-03-25`), las columnas de `productos` salen en `NULL` porque el código `999` no existe en el catálogo (posible error de carga o dato huérfano).

### 4. ¿Cuándo usarías `FULL OUTER JOIN` en un caso real de negocio?
Usaría **`FULL OUTER JOIN`** cuando necesite hacer una **auditoría integral o conciliación entre dos fuentes de datos** donde **ambos lados pueden tener registros sin contrapartida** y no quiero perder información de ninguno.

Por ejemplo:
* Conciliar un **catálogo maestro de productos o clientes** contra un **sistema de facturación o transacciones**, para detectar tanto ítems sin actividad como movimientos con códigos inexistentes o mal cargados.
* Cruzar **cuentas corrientes o liquidaciones de dos sistemas distintos** (por ejemplo, registros internos vs. reportes externos) para ver coincidencias, diferencias y partidas pendientes en ambos extremos en una sola vista.