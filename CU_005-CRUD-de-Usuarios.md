### Crear login de acceso por nivel del usuario 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | CRUD de Usuarios  |
| Descripción | Se debe de crear una ventana en donde el usuario de nivel 1 pueda por medio de un botón, ingresar usuarios con las siguientes características: código de usuario, contraseña y nivel, esta información se deberá de mostrar en una tabla con los mismos campos solicitados, En dicha tabla se podrá hacer una consulta individual por código de usuario, consulta general, actualizar un usuario y eliminar usuario, se deberá de implementar un botón para cada una de las acciones mencionadas.|
| Datos entrada| nombre de usuario, contraseña, nivel de usuario |
| Datos salida|  |
| Actor | Usuario |
| Requerimiento  base  | RQ_004|
| Precondiciones  | Registro en la base de datos de un usuario de nivel 1  |
| Postcondiciones |  |
| Mockup| 
![image](https://user-images.githubusercontent.com/72029740/140018639-4e1d3b14-079a-4918-b289-4890ef17bd1d.png)
 |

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