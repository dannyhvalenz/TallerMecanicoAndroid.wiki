## Descripcion del caso de uso

| **Nombre del Caso de Uso** | **Ver  automóviles del cliente**                             |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | José Luis Parada Cruz                                        |
| **Fecha de creación**      | 6 de abril del 2019                                          |
| **Fecha de modificación**  |                                                              |
| **Descripción**            | El administrador visualiza los automóviles de un cliente determinado |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador se encuentra en la ventana “Consultar cliente” |
| **Flujo normal**           | 1. El administrador presiona "Automóviles del Cliente"<br />2. El sistema recupera y muestra una lista con  la información de los AUTOMÓVILES del CLIENTE seleccionado (EX 1) (FA 1)<br />3. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - No hay automóviles asociados al cliente**<br />1. El sistema muestra un mensaje “No existen automóviles asociados al cliente”<br />2. Fin del caso de uso |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se muestra una lista con los automóviles del cliente         |

## Diagrama de Robustez

![Robustez - Ver automoviles del cliente]()

## Diagrama de Secuencia
