### Generar un reporte 
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | generar un reporte |
| Descripción | Debe generar un reporte donde se muestren los productos del inventario con el siguiente formato: código del producto / nombre del producto / cantidad disponible / cantidad de ventas / valor ventas totales del producto |
| Datos entrada| Código del producto, nombre del producto, cantidad disponible, la cantidad comprada, valor de cada producto. |
| Datos salida| archivo txt |
| Actor | Usuario |
| Requerimiento  base  | RQ_002|
| Precondiciones  | Tener la base de datos y la tabla para poder realizar el informe |
| Postcondiciones | N/A |
| Mockup| ![Reporte](https://user-images.githubusercontent.com/72029740/116322340-7de96680-a781-11eb-9f77-be225d74832e.PNG) ![txt](https://user-images.githubusercontent.com/72029740/116322454-bc7f2100-a781-11eb-860b-2eacec0b43eb.PNG) |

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