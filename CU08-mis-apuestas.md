### Ver mis apuestas
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Ver mis apuestas |
| Descripción | El cliente podrá ver las apuestas que tiene asignadas. Donde podrá ver el estado de la apuesta. Activa: no ha terminado el juego Inactiva: finalizada. Y podrá ver si gano o no en esta apuesta.  |
| Datos entrada| N/A |
| Datos salida| Visualización mis apuestas |
| Actor | Cliente |
| Requerimiento  base  | REQAPPUESTA0009 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción de “visualizar mis apuestas”	  | 2. Muestra el listado de apuestas en las que el cliente apostó|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Ingresa a la opción de “visualizar mis apuestas” | 3.1. No tiene apuestas |
|  | 3.2. Mensaje en pantalla "No tiene apuestas"|
|  | 3.3. Volver a la pantalla de inicio |