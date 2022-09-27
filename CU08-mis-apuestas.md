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
| Mockup| ![mockupmedicos](https://github.com/resanchezv/appUesta/blob/07962bee0547307c333baf702f16d668233b988f/mis_apuestas.png)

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