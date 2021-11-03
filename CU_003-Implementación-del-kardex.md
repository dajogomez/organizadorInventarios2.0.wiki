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
| 1. usa el botón para generar el reporte |  |
| | 2. Se conecta a la base de datos |
| | 3. toma la información de la base de datos  |
| | 4. los guarda temporalmente  |
| | 5. crea un archivo txt  |
| | 6. pasa la información guardada al archivo txt  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No se conecta a la base de datos | |
|  | 2.1 Mensaje en pantalla "No se pudo realizar la conexión a la base de datos o a la tabla "|
|  | 2.2 Volver a la ventana principal |
| 3. No hay registros en la base de datos  | |
|  |3.1. no guarda la información en el txt|
|  | 3.1. Mensaje en pantalla " No se encuentran ningún registro en la base de datos   " |
|  |  3.2. Volver a la ventana principal |