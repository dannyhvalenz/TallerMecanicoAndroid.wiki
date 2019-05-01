## Descripción de caso de uso

| Nombre del Caso de Uso | **Agregar cliente**                                          |
| ---------------------- | ------------------------------------------------------------ |
| **Autor**                  | Daniela Hernández Valenzuela                                 |
| **Fecha de creación**      | 26 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de Abril del 2018                                          |
| **Descripción**            | El administrador agrega un cliente al sistema                |
| **Actor(es)**            | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador estaba en la ventana “Visualizar Clientes”<br />- El administrador ha presionado “Agregar” |
| **Flujo normal**           | 1. El sistema solicita los datos de CLIENTE (Nombre, correo, teléfono y dirección)<br />2. El administrador ingresa los datos solicitados <br />3. El administrador presiona “Agregar Cliente” (FA 1)<br />4. El sistema valida los campos y guarda el CLIENTE en la base de datos (FA 2) (EX 1)<br />5. El sistema muestra mensaje “Se ha registrado el cliente en la base de datos ”<br />6. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - Presiona cancelar**<br />1. El administrador presiona “Regresar”<br />2. El sistema muestra la pantalla “Visualizar Clientes”<br />3. Fin del caso de uso <br />**FA 2 - Campos inválidos**<br />1. El sistema muestra mensaje “Hay campos vacíos”<br />2. El sistema enfoca el primer campo vacío<br />3. Regresa al paso 2 |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se registra al cliente en la base de datos                   |

## Diagrama de Robustez

![Robustez - Agregar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Robustez/Robustez%20-%20Agregar%20cliente.png)

## Diagrama de Secuencia

![Secuencia - Agregar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Secuencia/Secuencia%20-%20Agregar%20cliente.png)