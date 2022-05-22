| Campo| Información|
| -----| ---- |
| Nombre | Adicionar en cuenta de ahorros|
| Descripción | Adicionar en una cuenta de ahorros un valor mayor que el saldo de la cuenta ya creada o encontrada. |
| Datos entrada| valor a adicionar |
| Datos salida| saldo de la cuenta|
| Actor | cliente |
| Requerimiento  base  | RQ03|
| Precondiciones  | Encontrar cuenta|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentaahorros]( https://i.picasion.com/pic92/18e28b33f24362c0fa24aaa79abfd5d0.gif)|
|Autor|Andrea Bolivar|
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
|  | 4.3. Volver a la pantalla principal|