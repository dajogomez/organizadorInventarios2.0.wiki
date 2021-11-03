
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
| 1. Llena los campos de texto requeridos |  |
| 2. Hace "Click" en el botón AÑADIR| |
| | 3. Validar que los campos no estén vacíos  |
| | 4. Validar que los datos correspondan al tipo de dato solicitado |
| | 5. Conectar con  la base de datos  |
| | 6. Registrar los datos en la tabla de la base de datos   |
| | 7. Mostrar la información de la base de datos en la tabla de la ventana   |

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

