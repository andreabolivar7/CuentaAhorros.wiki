| Campo| Información|
| -----| ---- |
| Nombre | Buscar cuenta de ahorros |
| Descripción | Buscar una cuenta de ahorros que ya este creada, para ello se necesitara ingresar el numero de identificación. |
| Datos entrada| numero de identificación  |
| Datos salida| Datos de la cuenta creada como el nombre, tipo de identificación y número de asignación|
| Actor | cliente |
| Requerimiento  base  | RQ02|
| Precondiciones  | Cuenta creada|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentaahorros]( https://i.picasion.com/pic92/46ebfade88bc5ed2ffd26649d4c56a30.gif)|
|Autor|Andrea Bolivar|
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar datos de entrada| |
| 2. Hacer click sobre botón "Buscar" | 2.1. Validar que los datos no estén vacíos | 
| | 2.2. Buscar el numero de identificación en la lista |
|3. Mostrar datos en la lista| |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. Los datos no son vacíos | 4.1. No existe  |
|  | 4.2. Mensaje en pantalla "No se encontró la cuenta"|
|  | 4.3. Volver a la pantalla principal|
