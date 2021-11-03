### Crear login de acceso por nivel del usuario 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | Crear login de acceso por nivel del usuario  |
| Descripción | Desarrollar un login  que se maneje con una jerarquía de 3 niveles: el usuario del nivel 1 tendrá todos los permisos de la aplicación, es decir podrá hacer la gestión de productos (ingresar, consultar, eliminar y actualizar), realizar el registro de entradas y salidas del Kardex y también realizar la gestión de este mismo, además podrá realizar la gestión de usuarios (ingresar, consultar, eliminar y actualizar), el usuario de nivel 2 solo podrá hacer la gestión de productos y realizar el registro de entradas y salidas del del Kardex y también realizar la gestión de este mismo por ultimo, el usuario de nivel 3 solo podrá visualizar los productos y registros del Kardex|
| Datos entrada| nombre de usuario, contraseña, nivel de usuario |
| Datos salida|  |
| Actor | Usuario |
| Requerimiento  base  | RQ_004|
| Precondiciones  | Registro en la base de datos de un usuario de cualquier nivel |
| Postcondiciones |  |
| Mockup| ![image](https://user-images.githubusercontent.com/72029740/140015562-f7b25a39-8c95-4cf3-ac92-88ed44f637df.png) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita el nombre de usuario |  |
| 2. Digita la contraseña|  |
| 3. Presiona el botón para enviar la información| |
| | 4. Se conecta con la base de datos|
| | 5. Valida la información suministrada con la base de datos|
| | 6. Toma el dato "nivel de usuario" de la base de datos|
| | 7. Redirige al usuario a la ventana del inventario con sus respectivos permisos|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. No se conecta a la base de datos | |
|  | 1.1 Mensaje en pantalla "No se pudo realizar la conexión a la base de datos o a la tabla "|
|  | 1.2 Volver a la ventana principal |
| 2. Digito un nombre de usuario o una contraseña errónea  | |
|  |2.1. Verificar los datos ingresados con la base de datos|
|  |2.1. Mensaje en pantalla " Su nombre de usuario o contraseña son incorrectos  " |
|  |2.2. Volver a la ventana principal |