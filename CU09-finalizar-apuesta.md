### Finalizar apuestas
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Finalizar apuestas |
| Descripción | El administrador deportivo mediante un botón podrá finalizar el evento, solo si la fecha de finalización del evento ya se cumplió. haciendo el descuento o ingreso del dinero a los usuarios de la apuesta. Y podrá ver si gano o no en esta apuesta.  |
| Datos entrada| N/A |
| Datos salida| Descuento o ingreso del dinero|
| Actor | Cliente - Administrador deportivo |
| Requerimiento  base  | REQAPPUESTA0009 |
| Precondiciones  | Debe existir un evento finalizado |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción de “finalizar apuestas”  | 2. Muestra el listado de apuestas donde es administrador|
| 3.  Da click al botón “finalizar”  del evento que quiera finalizar | 4.  Finaliza el evento deportivo |
| | 5. Descuenta o agrega el dinero a la cuenta del cliente |
| | 6. Descuenta o agrega el dinero a la cuenta del administrador deportivo |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|