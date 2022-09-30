### Validar administrador
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Validar administrador |
| Descripción | El usuario super administrador del sistema podrá aceptar o no a los usuarios administradores de eventos.  |
| Datos entrada| se guarda fecha y hora |
| Datos salida| Validación del usuario |
| Actor | Super Administrador |
| Requerimiento  base  | REQAPPUESTA0004 |
| Precondiciones  | Usuarios administradores deportivos pendientes por validar |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://github.com/resanchezv/appUesta/blob/559782aa7d1a762fe316f128ddb1908794172cdc/validar_administrador.png)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción de "Validar usuarios" |  2. Presenta lista de los usuarios administradores pendientes por validar. |
| 2.  da click al botón "Validar" de cada usuario que quiere aceptar| 4. Actualiza la BD de usuario dando el permiso de administrador |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 1.  Ingresa a la opción de "Validar usuarios" | 2. No hay datos para mostrar.  |
|  | 2.2. Mensaje en pantalla "Datos vacíos"|