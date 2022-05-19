| Campo| Información|
| -----| ---- |
| Nombre | Adicionar valor a la cuenta |
|Autor|Andrea Bolivar|
| Descripción | Adicionar un valor mayor que 0 en la cuenta de ahorros ya creada o buscada. |
| Datos entrada| valor a adicionar |
| Datos salida| saldo de la cuenta|
| Actor | cliente |
| Requerimiento  base  | RQ03|
| Precondiciones  | Encontrar cuenta|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentaahorros]( https://i.picasion.com/pic92/522fb3e2d668f9d1b395058802e429ac.gif)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar datos de entrada| |
| 2. Hacer click sobre botón "Adicionar" | 2.1. Validar que los datos no estén vacíos | 
| | 2.2. Validar el valor|
|3. Mostrar el saldo de la cuenta modificado| |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. Los datos no son vacíos | 4.1. No se pudo hacer la adición |
|  | 4.2. Mensaje en pantalla "transacción fallida"|
|  | 4.3. Volver a la pantalla de adicionar cuenta|