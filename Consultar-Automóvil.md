## Descripción del caso de uso

| **Nombre del Caso de Uso** | **Consultar automóvil**                                      |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | José Luis Parada Cruz                                        |
| **Fecha de creación**      | 27 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador consulta la información de uno de los automóviles del cliente determinado |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador ha presionado “Automóviles del cliente” |
| **Flujo normal**           | 1. El sistema recupera y muestra una lista con los AUTOMÓVIL del  CLIENTE seleccionado (EX 1) (FA 1)<br />2. El administrador selecciona un AUTOMÓVIL<br />3. El sistema muestra ventana “Consultar automóvil”<br />4. El sistema recupera y muestra los datos del AUTOMÓVIL seleccionado (EX 1)<br />5. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - No hay automóviles registrados**<br />1. El sistema no cuenta con automóviles asociados al cliente <br />2. El sistema muestra un mensaje “El cliente no tiene automóviles registrados”<br />3. Fin del caso de uso |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se muestra la información del automóvil seleccionado         |

## Diagrama de Robustez

![Robustez - Consultar Automovil]()

## Diagrama de Secuencia
