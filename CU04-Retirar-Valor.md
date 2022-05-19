| Campo| Información|
| -----| ---- |
| Nombre | Retirar valor |
|Autor|Andrea Bolivar|
| Descripción | Retirar un valor que sea menor al saldo del valor inicial en la cuenta de ahorros ya creada o buscada. |
| Datos entrada| valor a retirar |
| Datos salida| saldo de la cuenta|
| Actor | cliente |
| Requerimiento  base  | RQ04|
| Precondiciones  | Encontrar cuenta|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentaahorros]( https://i.picasion.com/pic92/c61b7f52dc758153ecdf2971bc34bffa.gif)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar datos de entrada| |
| 2. Hacer click sobre botón "Retirar" | 2.1. Validar que los datos no estén vacíos | 
| | 2.2. Validar el valor|
|3. Mostrar el saldo de la cuenta modificado| |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. Los datos no son vacíos | 4.1. No se pudo hacer el retiro |
|  | 4.2. Mensaje en pantalla "retiro fallido"|
|  | 4.3. Volver a la pantalla de retirar cuenta|