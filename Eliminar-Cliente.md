## Descripcion de caso de uso

| **Nombre del Caso de Uso** | **Eliminar cliente**                                         |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Daniela Hernandez Valenzuela                                 |
| **Fecha de creación**      | 26 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador elimina un cliente del sistema              |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | El administrador ha iniciado sesiónSe ha seleccionado un cliente |
| **Flujo normal**           | 1. El sistema recupera y muestra los datos de CLIENTE (EX 1)<br />2. El administrador presiona “Eliminar”<br />3. El sistema muestra mensaje “¿Desea eliminar a este cliente?” <br />4. El administrador presiona “Si” (FA 1)<br />5. El sistema elimina al CLIENTE de la base de datos (EX 1)<br />6. El sistema muestra mensaje “Se ha eliminado al cliente en la base de datos ”<br />7. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - Presiona no**<br />1. El administrador presiona “No”<br />2. El sistema quita el mensaje de eliminacion<br />3. Fin del caso de uso |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se elimina al cliente en la base de datos                    |

## Diagrama de Robustez

![Robustez - Eliminar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Robustez/Robustez%20-%20Eliminar%20Cliente.png)

## Diagrama de secuencia

![Secuencia - Eliminar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Secuencia/Secuencia%20-%20Eliminar%20Cliente.png)