## Descripcion del Caso de Uso

| **Nombre del Caso de Uso** | **Visualizar Clientes**                                      |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Rubén Raúl Hernández Mac-Kinley                              |
| **Fecha de creación**      | 26 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador visualiza los clientes registrados en el sistema |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | El administrador ha iniciado sesión                          |
| **Flujo normal**           | 1. El administrador presiona “Buscar por cliente” desde el Menú (Drawer)<br />2. El sistema muestra ventana “Visualizar clientes”<br />3. El sistema recupera y muestra una lista con los nombres de los CLIENTE registrados en la Base de Datos (EX 1) (FA 1)<br />4. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - No hay clientes registrados**<br />1. El sistema no cuenta con clientes registrados<br />2. El sistema muestra un mensaje “No existen clientes registrados”<br />3. Fin del caso de uso |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se muestra la lista de los clientes registrados en el sistema |

## Diagrama de Robustez

![Robustez - Visualizar Clientes](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Robustez/Robustez%20-%20Visualizar%20Clientes.png)

## Diagrama de Secuencia

![Secuencia - Visualizar Clientes](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Secuencia/Secuencia%20-%20Visualizar%20Clientes.png)