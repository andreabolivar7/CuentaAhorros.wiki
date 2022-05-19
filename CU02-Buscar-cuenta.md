| Campo| Información|
| -----| ---- |
| Nombre | Buscar cuenta |
|Autor|Andrea Bolivar|
| Descripción | Buscar una cuenta de ahorros que ya este creada, para ello se necesitara ingresar el numero y tipo de identificación. |
| Datos entrada| numero de identificación y tipo de identificación  |
| Datos salida| Datos de la cuenta creada |
| Actor | cliente |
| Requerimiento  base  | RQ02|
| Precondiciones  | Cuenta creada|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentaahorros]( https://i.picasion.com/pic92/522fb3e2d668f9d1b395058802e429ac.gif)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar datos de entrada| |
| 2. Hacer click sobre botón "Buscar" | 2.1. Validar que los datos no estén vacíos | 
| | 2.2. Buscar el numero y el tipo de identificación en la lista |
|3. Mostrar datos en la lista| |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. Los datos no son vacíos | 4.1. No existe  |
|  | 4.2. Mensaje en pantalla "No se encontró la cuenta"|
|  | 4.3. Volver a la pantalla de buscar cuenta|
