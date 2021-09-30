### Crear login de acceso por nivel del usuario 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | Crear login de acceso por nivel del usuario  |
| Descripción | Crear un sistema de autentificación para usuarios el cual posea 3 niveles, el nivel 1 podrá hacer reportes, visualizar, ingresar, actualizar y eliminar productos del inventario, además podrá añadir, modificar y borrar usuarios de cualquier nivel, los usuarios de nivel 2 solo podrán hacer reportes, visualizar, ingresar, actualizar y eliminar productos del inventario y por ultimo los usuarios de nivel 3 solo podrán visualizar y hacer un reporte de los productos dentro del inventario, A su vez se deberá crear un menú principal con dos campos de texto en donde los usuarios puedan digitar su nombre de usuario y contraseña, también es necesario un botón para que los usuarios puedan enviar la información suministrada.|
| Datos entrada| nombre de usuario, contraseña, nivel de usuario |
| Datos salida|  |
| Actor | Usuario |
| Requerimiento  base  | RQ_005|
| Precondiciones  | Base de datos de usuarios |
| Postcondiciones | CU_001, CU_002, CU_003 |
| Mockup| ![image](https://user-images.githubusercontent.com/79286658/135362732-b996dd82-e412-42ce-93ea-603909c03bbe.png) |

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