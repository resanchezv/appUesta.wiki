### Ingresar a la aplicación
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Ingresar a la aplicación |
| Descripción | La aplicación deberá permitir el ingreso con usuario y contraseña para su respectiva validación de datos, a continuación verá la información correspondiente a su perfil.  |
| Datos entrada| Usuario, Contraseña |
| Datos salida| Página de inicio de la aplicación |
| Actor | Cliente - Administrador deportivo |
| Requerimiento  base  | REQAPPUESTA0002 |
| Precondiciones  | Existencia del usuario en la BD |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://github.com/resanchezv/appUesta/blob/54d3db502d8b199263f499affab628e1e2bc38f2/ingresar_aplicacion.png)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa usuario y contraseña  |  |
| 2.  da click al botón "Ingresar"| 3. Valida que el usuario esté creado  |
| | 4. Valida que la contraseña sea correcta |
| | 5. Redirige al usuario a la página principal |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. da click al botón "Ingresar" | 2.1. No existe el usuario|
|  | 2.2. Mensaje en pantalla "No existe el usuario"|


| Paso | Solución|
| -----| ---- |
| 2. da click al botón "Ingresar" | 3. Valida que el usuario esté creado |
|  | 4. Valida que la contraseña sea correcta |
|  | 4.1. Mensaje en pantalla "Contraseña incorrecta"|