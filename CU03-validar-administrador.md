### Validar administrador
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Validar administrador |
| Descripción | El usuario super administrador del sistema podrá aceptar o no a los usuarios administradores de eventos.  |
| Datos entrada| N/A |
| Datos salida| Validación del usuario |
| Actor | Super Administrador |
| Requerimiento  base  | REQAPPUESTA0004 |
| Precondiciones  | Usuarios administradores deportivos pendientes por validar |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción de "Validar usuarios" |  2. Presenta lista de los usuarios administradores pendientes por validar. |
| 2.  da click al botón "Validar" de cada usuario que quiere aceptar| 4. Actualiza la BD de usuario dando el permiso de administrador |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|