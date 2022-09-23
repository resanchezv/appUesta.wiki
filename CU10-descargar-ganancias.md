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
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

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
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|