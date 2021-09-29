
| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | Visualización del stock del inventario |
| Descripción | Mostrar la información del inventario con el siguiente formato: código del producto, nombre del producto, fecha de vencimiento del producto, la fecha de registro en el inventario , valor de cada producto , la cantidad comprada y la cantidad disponible|
| Datos entrada| Código del producto , nombre del producto, fecha de vencimiento del producto,  la fecha de registro y valor de cada producto , la cantidad comprada y la cantidad disponible. |
| Datos salida| N/A |
| Actor | Usuario  |
| Requerimiento  base  | RQ_001|
| Precondiciones  | Tener la base de datos y la tabla para poder mostrar la información del inventario |
| Postcondiciones | N/A |
| Mockup| Muestra de la tabla ![tabla bases de datos](https://user-images.githubusercontent.com/72029740/118024675-97afaf80-b324-11eb-839b-9d9fc77cce35.PNG) |

## Flujo

| Actor | Sistema|
| -----| ---- |  
| 1. Abre la aplicación |  | 
| | 2. Busca la base de datos  |
| | 3. Se conecta a la base de datos |
| | 4. Muestra la información del inventario |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. No se conecta a la base de datos | |
|  | 2.1 Mensaje en pantalla "No se pudo realizar la conexión a la base de datos o a la tabla "|
|  | 2.2 Volver a la ventana principal |

