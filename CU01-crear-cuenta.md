| Campo| Información|
| -----| ---- |
| Nombre | Crear Cuenta |
|Autor|Andrea Bolivar|
| Descripción | La aplicación creara una cuenta de ahorros con los datos del cliente, tipo de identificación y nombres completos además de ello se debe contar con un valor inicial, este valor puede ser mayor o iguual a "0", los tipos de identificación son cédula ciudadana (C.C), tarjeta de identidad (T.I) u otro. |
| Datos entrada| nombres completos, tipo de identificación y valor inicial > 0 |
| Datos salida| numero y fecha de asignación |
| Actor | cliente |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentaahorros]( https://i.picasion.com/pic92/a54bfa28919bbe5b030e4ea785818670.gif)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click sobre botón "crear cuenta"| 1.2. Aparecerá el panel con los datos a ingresar|
| 2. Registrar los datos de entrada |  | 
|3. Hacer click sobre botón "Guardar" | 3.1. Validar que los datos no estén vacíos |
|| 3.2. Generar número y fecha de creación|
|| 3.3. Generar mensaje de creación de cuenta |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. Los datos no son vacíos | 4.1. No almaceno  |
|  | 4.2. Mensaje en pantalla "Datos vacíos"|
|  | 4.3. Volver a la pantalla de crear cuenta|
