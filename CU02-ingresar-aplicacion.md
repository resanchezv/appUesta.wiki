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
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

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
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|