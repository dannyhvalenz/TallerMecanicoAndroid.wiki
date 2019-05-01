## Descripcion del caso de uso

| **Nombre del Caso de Uso** | **Consultar reparación**                                     |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Edgar Ramón Gonzalez Contreras                               |
| **Fecha de creación**      | 6 de abril del 2019                                          |
| **Fecha de modificación**  |                                                              |
| **Descripción**            | El administrador consulta la información de una reparación de un automóvil determinado |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador ha seleccionado un automóvil<br />- El administrador ha presionado “Reparaciones del automovil”<br />- El administrador se encuentra en la ventana “Ver historial de reparaciones” |
| **Flujo normal**           | 1. El sistema recupera y muestra una lista con las REPARACIÓN del  AUTOMÓVIL seleccionado (EX 1) (FA 1)<br />2. El administrador selecciona una REPARACIÓNEl sistema muestra ventana “Consultar reparación”<br />3. El sistema recupera y muestra los datos de la REPARACIÓN seleccionada (EX 1)<br />4. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - No hay reparaciones registradas**<br />1. El sistema no cuenta con reparaciones asociados al automóvil <br />2. El sistema muestra un mensaje “El automóvil no tiene reparaciones registrados”<br />3. Fin del caso de uso |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se muestra la información de la reparación seleccionada      |

## Diagrama de Robustez

![Robustez - Consultar Reparacion]()

## Diagrama de Secuencia
