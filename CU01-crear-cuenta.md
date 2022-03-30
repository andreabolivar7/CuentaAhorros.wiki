| Campo| Información|
| -----| ---- |
| Nombre | Crear Cuenta |
|Autor|Andrea Bolivar|
| Descripción | La aplicación creara una cuenta de ahorros con los datos del cliente, tipo de identificación y nombres completos además de ello se debe contar con un valor inicial, este valor puede ser o empezar por "0", los tipos de identificación son cédula ciudadana (C.C), tarjeta de identidad (T.I) u otro, posteriormente le permitirá adicionar o retirar dinero de la cuenta. |
| Datos entrada| nombres completos, tipo de identificación y valor inicial |
| Datos salida| numero y fecha de asignación |
| Actor | cliente |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentaahorros]( https://i.picasion.com/pic92/522fb3e2d668f9d1b395058802e429ac.gif)|
||![mockupcuentaahorros](https://i.picasion.com/pic92/47e9fcea2426c8eb33a92048fd544d18.gif)|
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "crear cuenta"| 3. Validar que los datos no estén vacíos  |
| | 4. Generar número y fecha de creación|
|5. Hacer click sobre botón "Guardar" |Generar mensaje de creación de cuenta|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cuenta|
