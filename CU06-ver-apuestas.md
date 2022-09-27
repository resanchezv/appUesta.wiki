### Ver apuestas
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Ver apuestas |
| Descripción | El cliente al ingresar a la aplicación en la página de inicio puede ver los eventos que están vigentes en la fecha de inicio y hasta la fecha fin del mismo.  |
| Datos entrada| N/A|
| Datos salida| N/A |
| Actor | Cliente |
| Requerimiento  base  | REQAPPUESTA0007 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://github.com/resanchezv/appUesta/blob/e53c20c970b49fe1527a2f6692eab24267067279/apuestas.png)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción “ver apuestas”  |  2.  Presenta la información de las apuestas vigentes|
## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Ingresa a la opción “ver apuestas” | 1.1. No hay eventos deportivos|
|  | 1.2. Mensaje en pantalla "Datos vacíos"|
|  | 1.3. Volver a la pantalla de inicio de la aplicación |