## Descripcion del Caso de Uso

| **Nombre del Caso de Uso** | **Consultar cliente**                                        |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Rubén Raúl Hernández Mac-kinley                              |
| **Fecha de creación**      | 4 de abril del 2019                                          |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador consulta la información de un cliente determinado |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador se encuentra en la ventana “Visualizar clientes” |
| **Flujo normal**           | 1. El sistema recupera y muestra una lista con la información de los CLIENTE (EX 1) (FA 1)<br />2. El administrador selecciona un CLIENTE<br />3. El sistema muestra ventana “Consultar cliente”<br />4. El sistema recupera y muestra los datos del CLIENTE seleccionado (EX 1)<br />5. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - No hay clientes registrados**<br />1. El sistema no cuenta con clientes registrados<br />2. El sistema muestra un mensaje “No existen clientes registrados”<br />3. Fin del caso de uso |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se muestra la información del cliente seleccionado           |

## Diagrama de Robustez

![Robustez - Consultar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Robustez/Robustez%20-%20Consultar%20Cliente.png)

## Diagrama de Secuencia

![Secuencia - Consultar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Secuencia/Secuencia%20-%20Consultar%20Cliente.png)