| Campo| Información|
| -----| ---- |
| Autor | Andrea - 24/03/2022 |
| Nombre | Crear Cuenta |
| Descripción | La aplicación crea una cuenta de ahorros con los datos del cliente, tipo de identificación y nombres completos además de ello se debe contar con un valor inicial, los tipos de identificación son cédula ciudadana (C.C), tarjeta de identidad (T.I) u otro. |
| Datos entrada| nombres completos, tipo de identificación y valor inicial |
| Datos salida| N/A |
| Actor | cliente |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupcuentaahorros]( https://i.picasion.com/pic92/633c508e028a95c80501337a07c5f490.gif)|
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Generar número y fecha de creación|
| | 5. |
| | 6. |
| | 7. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cuenta|
