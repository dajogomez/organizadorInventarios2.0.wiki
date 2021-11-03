### Generar un reporte 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre |  implementación de base datos e inserción, eliminación y actualización de un producto |
| Descripción | Implementar la función de insertar un producto, para ello se debe de crear dos campos de texto para que el usuario pueda digitar el código del producto y el nombre del producto, posteriormente crear un botón con el que se almacenaran la información de los campos de texto en una base de datos, seguidamente se debe de crear una tabla para mostrar la información almacenada en la base de datos al usuario con los siguientes campos: código del producto y nombre del producto, se deben de crear dos botones: uno será el que ejecute la sentencia para actualizar el producto y otro para eliminar el producto, para realizar cualquiera de estas acciones es necesario seleccionar el producto en la tabla creada con anterioridad. |
| Datos entrada| código del producto y nombre del producto |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ_001|
| Precondiciones  | Tener la base de datos para almacenar los atos |
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/79286658/140015448-57bfa476-5cca-442c-bdd6-6c3b92638338.png) |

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
| 4. Hace "Click" en el botón "CONSULTAR" | |
| | 5. Validar que los campos no estén vacíos  |
| | 6. Validar que los datos correspondan al tipo de dato solicitado |
| | 7. Conectar con  la base de datos |
| | 8. Buscar el dato en la base de datos |
| | 9. Mostar el dato en la tabla |

| Actor | Sistema|
| -----| ---- |
| 1. Digita el nombre del producto a buscar |  |
| 4. Hace "Click" en el botón "CONSULTA GENERAL" | |
| | 5. Validar que los campos no estén vacíos  |
| | 6. Validar que los datos correspondan al tipo de dato solicitado |
| | 7. Conectar con  la base de datos |
| | 8. buscar los datos que coincidan con la palabra clave|
| | 9. MMostrar los datos en la tabla |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3.Algún campo está vacío  | |
|  |  3.1. No guarda los datos registrados |
|  |  3.2. Mensaje en pantalla "algún campo está vacío |
|  |  3.2. Volver a la ventana principal|
| 4. Se digita una letra en un campo numérico   | |
|  | 4.1. Mensaje en pantalla "Se digitó una letra en un campo de tipo numérico "|
|  | 4.2. Volver a la ventana principal |
| 5. No se conecta a la base de datos | |
|  | 5.1 Mensaje en pantalla "No se pudo realizar la conexión a la base de datos o a la tabla "|
|  | 5.2 Volver a la ventana principal |

| Paso | Solución|
| -----| ---- |
| 3. Todos los campos están vacíos  | |
|  |  3.1. No guarda los datos registrados |
|  |  3.2. Mensaje en pantalla "algún campo está vacío |
|  |  3.2. Volver a la ventana principal|
| 4. Se digita una letra en un campo numérico   | |
|  | 4.1. Mensaje en pantalla "Se digitó una letra en un campo de tipo numérico "|
|  | 4.2. Volver a la ventana principal |
| 5. No se conecta a la base de datos | |
|  | 5.1 Mensaje en pantalla "No se pudo realizar la conexión a la base de datos o a la tabla "|
|  | 5.2 Volver a la ventana principal |