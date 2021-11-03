### Generar un reporte 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | Implementación del kardex |
| Descripción | Se realiza la implementación del kardex en donde se muestra: el código del registro , fecha, nombre del producto, detalle, cantidad de entrada, valor de la entrada, cantidad de salida, valor de salida, cantidad total, valor por unidad , valor del inventario, hacer una consulta por el codigo del producto por código, consulta general de un registro y eliminar un registro   |
| Datos entrada| Código del producto |
| Datos salida| archivo txt |
| Actor | Usuario |
| Requerimiento  base  | RQ_003|
| Precondiciones  | Tener un producto registrado en la base de datos y por lo menos un registro de entrada |
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/72029740/140015108-27d0e688-4109-4d4d-b98d-8351fb3afdbb.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Llena los campos de texto requeridos |  |
| 2. Hace "Click" en el botón AÑADIR| |
| | 3. Validar que los campos no estén vacíos  |
| | 4. Validar que los datos correspondan al tipo de dato solicitado |
| | 5. Conectar con  la base de datos  |
| | 6. Registrar los datos en la tabla de la base de datos   |
| | 7. Mostrar la información de la base de datos en la tabla de la ventana   |

| Actor | Sistema|
| -----| ---- |
| 1. hace "Click" en uno de los productos de la tabla para poder seleccionarlo |  |
| 2. Llena los campos de registro |  |
| 4. Hace "Click" en el botón "ACTUALIZAR" | |
| | 5. Validar que los campos no estén vacíos  |
| | 6. Validar que los datos correspondan al tipo de dato solicitado |
| | 7. Conectar con  la base de datos |
| | 8. Actualizar los datos en la tabla de la base de datos   |
| | 9. Mostrar la información de la base de datos en la tabla de la ventana   |


| Actor | Sistema|
| -----| ---- |
| 1. hace "Click" en uno de los productos de la tabla para poder seleccionarlo |  |
| 2. Hace "Click" en el botón "ELIMINAR" | |
| | 3. Conectar con  la base de datos |
| | 4. Eliminar los datos en la tabla de la base de datos   |
| | 5. Mostrar la información de la base de datos en la tabla de la ventana   |

| Actor | Sistema|
| -----| ---- |
| 1. Digita el codigo del producto a buscar |  |
| 4. Hace "Click" en el botón "BUSCAR" | |
| | 5. Validar que los campos no estén vacíos  |
| | 6. Validar que los datos correspondan al tipo de dato solicitado |
| | 7. Conectar con  la base de datos |
| | 8. Buscar el dato en la base de datos |
| | 9. Mostar el dato en la tabla |

| Actor | Sistema|
| -----| ---- |
| | 1. Conectar con la base de datos |
| | 2. buscar los datos que coincidan con la palabra clave|
| | 3. Mostrar la información de la base de datos en la tabla de la ventana |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1.Algún campo está vacío  | |
|  |  1.1. No guarda los datos registrados |
|  |  1.2. Mensaje en pantalla "algún campo está vacío |
|  |  1.2. Volver a la ventana principal|
| 2. Se digita una letra en un campo numérico   | |
|  | 2.1. Mensaje en pantalla "Se digitó una letra en un campo de tipo numérico "|
|  | 2.2. Volver a la ventana principal |
| 3. No se conecta a la base de datos | |
|  | 3.1 Mensaje en pantalla "No se pudo realizar la conexión a la base de datos o a la tabla "|
|  | 3.2 Volver a la ventana principal |



