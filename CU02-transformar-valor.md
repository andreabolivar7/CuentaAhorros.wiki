| Campo| Información|
| -----| ---- |
| Nombre | Transformar valor|
|Autor|Andrea Bolivar|
| Descripción | la aplicación permitirá adicionar o retirar dinero de la cuenta de ahorros teniendo en cuenta el valor inicial que se digito. |
| Datos entrada| adicionar y retirar |
| Datos salida| creación de cuenta|
| Actor | cliente |
| Requerimiento  base  | RQ02|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![mockupcuentaahorros](https://i.picasion.com/pic92/47e9fcea2426c8eb33a92048fd544d18.gif)|
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que el valor no sea negativo|
| |Generar mensaje de creación de cuenta|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cuenta|