
| Campo| Información|
| -----| ---- |
| Autor | Juan Esteban Gómez  |
| Nombre | Registro de entradas y salidas |
| Descripción | Realizar el registro de las entradas y salidas del kardex |
| Datos entrada| el código del producto que se quiere realizar la entrada y la salida , la cantidad a ingresar o salir y el valor por unidad para la entrada |
| Datos salida| N/A |
| Actor | Usuario  |
| Requerimiento  base  | RQ_002|
| Precondiciones  | tener producto de la operación registrado en la base de datos |
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/72029740/140009611-c800f72b-a6f6-4a30-98ab-056a4b27c13a.png) 
| |![image](https://user-images.githubusercontent.com/72029740/140009698-ac0d5f24-75af-47ca-975e-24e19e48b6ac.png) |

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