### Descargar ganancias
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Descargar ganancias |
| Descripción | En la pantalla de descargar ganancias el usuario puede retirar el dinero que tenga en la cuenta, mediante un botón que ingresará el dinero a una cuenta registrada. |
| Datos entrada| N/A |
| Datos salida| Ganancias cargadas en la cuenta del usuario |
| Actor | Cliente - Administrador deportivo |
| Requerimiento  base  | REQAPPUESTA0011 |
| Precondiciones  | Debe tener dinero en la cuenta |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://github.com/resanchezv/appUesta/blob/cdf26105e91d2620cf1a6192f9f26804b9d26fdd/descargar.png)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción “descargar ganancias”  |  |
| 2.  Ingresar el valor a descargar|   |
| 3.  Dar click al botón “descargar”  | 4. Valida la información |
| | 5. Retira de la cuenta el dinero |
| | 6. Mediante un servicio hace la gestión con la cuenta del cliente |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Dar click al botón “descargar | 3.1. No tiene disponible  |
|  | 3.2. Mensaje en pantalla "No tiene ese dinero lo maximo que puede retirar es $ 00"|