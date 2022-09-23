### Apostar en evento
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Apostar en evento |
| Descripción | El cliente al ingresar a la pantalla de los eventos vigentes, mediante un botón podrá registrar su apuesta a uno de los equipos seleccionados. El dinero será descontado de la cuenta del cliente.  |
| Datos entrada| Equipo a apostar, Valor de apuesta, Botón |
| Datos salida| Visualización mis apuestas |
| Actor | Cliente  |
| Requerimiento  base  | REQAPPUESTA0008 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción “ver apuestas”  |  |
| 2.  Click al botón “apostar | 3. Valida si el usuario tiene el dinero suficiente  |
| | 4. Descuenta el dinero de la cuenta del usuario |
| | 5. Crea la apuesta en la BD |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Click al botón “apostar | 2.1. No cuenta con el dinero suficiente|
|  | 3.2. Mensaje en pantalla "No cuenta con el dinero suficiente, debe ir a cargar dinero"|
|  | 3.3. Volver a la pantalla de mis apuestas |