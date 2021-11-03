### Generar un reporte 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre |  implementación de base datos e inserción, eliminación y actualización de un producto |
| Descripción | Implementar la función de insertar un producto, para ello se debe de crear dos campos de texto para que el usuario pueda digitar el código del producto y el nombre del producto, posteriormente crear un botón con el que se almacenaran la información de los campos de texto en una base de datos, seguidamente se debe de crear una tabla para mostrar la información almacenada en la base de datos al usuario con los siguientes campos: código del producto y nombre del producto, se deben de crear dos botones: uno será el que ejecute la sentencia para actualizar el producto y otro para eliminar el producto, para realizar cualquiera de estas acciones es necesario seleccionar el producto en la tabla creada con anterioridad. |
| Datos entrada| código del producto y el nombre del producto |
| Datos salida| N/A |
| Actor | Usuario |
| Requerimiento  base  | RQ_001|
| Precondiciones  | Tener la base de datos para almacenar los atos |
| Postcondiciones | N/A |
| Mockup| ![mockupRegistro](https://user-images.githubusercontent.com/72029740/118027808-f7f42080-b327-11eb-99c5-55c7e04bf011.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Llena los campos de registro |  |
| 2. Hace "Click" en el botón registrar | |
| | 3. Validar que los datos no están vacíos  |
| | 4. Validar que los datos correspondan al tipo de dato solicitado |
| | 5. Conectar con la tabla y la base de datos  |
| | 6. Registrar los datos en la tabla de la base de datos   |
| 7. Hace "Click" en el botón Limpiar|  |
| |  8. el sistema limpia los campos de registro|
| |  9. Mensaje en pantalla " Se limpiaron los campos correctamente "|

| Actor | Sistema|
| -----| ---- |
| 1. Llena los campos de registro |  |
| 2. Hace "Click" en el botón actualizar | |
| | 3. Validar que los datos no están vacíos  |
| | 4. Validar que los datos correspondan al tipo de dato solicitado |
| | 5. Conectar con la tabla y la base de datos  |
| | 6. Registrar los datos en la tabla de la base de datos   |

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