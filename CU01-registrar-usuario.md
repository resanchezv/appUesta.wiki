### Registrar usuario
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/03/2022 |
| Nombre | Registrar usuario |
| Descripción | Se requiere que el usuario pueda registrarse como cliente o administrador deportivo.  |
| Datos entrada| Usuario, Contraseña, Correo, Celular, Cuenta, Tipo de perfil |
| Datos salida| Página de login de la aplicación |
| Actor | usuario |
| Requerimiento  base  | REQAPPUESTA0001 |
| Precondiciones  | Que el usuario no exista en la app |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  ingresa los datos  |  |
| 2.  da click al botón "Registrar"| 3. Valida la información en la BD  |
| | 4. Crea el usuario |
| | 5. Devuelve a la página de login |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|