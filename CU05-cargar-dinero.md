### Cargar dinero
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ricardo Sánchez- 17/09/2022 |
| Nombre | Cargar dinero |
| Descripción | El usuario puede ingresar a la pantalla de cargar dinero y podrá depositar hasta 1.000.000 pesos.  |
| Datos entrada| Valor a cargar, Usuario, fecha creación |
| Datos salida| Registro del dinero |
| Actor | Cliente - Administrador deportivo |
| Requerimiento  base  | REQAPPUESTA0006 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  Ingresa a la opción "Cargar dinero"  |  |
| 2.  Ingresa el valor a cargar  |   |
| 3.  Da click al botón “Cargar” | 4. Valida la información |
| | 5. Se conecta a PSE |
| | 5. Carga el dinero en la aplicación |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 2.  Ingresa el valor a cargar | 2.1.  El valor ingresado o el valor total que tiene cargado supera 1.000.000 |
|  | 2.2. Mensaje en pantalla "No puede ingresar mas de 1.000.000"|
|  | 2.3. Volver a la pantalla de cargar dinero |