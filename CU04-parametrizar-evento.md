### Parametrizar evento deportivo
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Parametrizar evento deportivo |
| Descripción | Un administrador puede crear el evento deportivo junto con sus datos. para que los clientes puedan ver y apostar en una vigencia. El valor apostado debe ser igual a la multiplicación del precio de apuesta y la cantidad de jugadores, en cuyo caso el administrador deportivo deberá tener el valor disponible en su cuenta y se descontará de su cuenta.  |
| Datos entrada| Nombre evento, Fecha evento, Fecha Fin para apostar, Fecha finalización del evento, Descripción del evento, Equipo 1, Equipo 2, Precio de apuesta, Cantidad de jugadores, Valor apostado |
| Datos salida| Registro del evento |
| Actor | Administrador deportivo |
| Requerimiento  base  | REQAPPUESTA0005 |
| Precondiciones  | El usuario debe ser administrador deportivo |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción de "Creación de evento deportivo"  |  |
| 2.  Llena el formulario con la información requerida |  |
| 3.  Da click al botón de "crear". | 4. Valida la información ingresada |
| | 5. Inserta el registro en la BD |
| | 6. Listado de eventos creados por el usuario |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Da click al botón de "crear" | 3.1. La informacion ingresada no es valida |
|  | 3.2. Mensaje en pantalla "No se pudo crear el registro en la BD"|