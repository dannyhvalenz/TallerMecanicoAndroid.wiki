## Descripcion del caso de uso

|  Nombre del caso de uso   | **Eliminar automóvil**                                       |
| :-----------------------: | ------------------------------------------------------------ |
|         **Autor**         | José Luis Parada Cruz                                        |
|   **Fecha de creación**   | 27 de marzo del 2019                                         |
| **Fecha de modificación** | 6 de abril del 2019                                          |
|      **Descripción**      | El administrador elimina un automóvil de la base de datos.   |
|       **Actor(es)**       | Administrador                                                |
|    **Precondiciones**     | - El administrador ha iniciado sesión.<br />- El administrador ha seleccionado un cliente<br />- El administrador ha seleccionado un automóvil<br />- El administrador se encuentra en la ventana “Consultar automóvil” |
|     **Flujo normal**      | 1. El sistema recupera y muestra los datos del AUTOMÓVIL (EX 1)<br />2. El administrador presiona “Eliminar”. <br />3. El sistema muestra mensaje “¿Desea eliminar este automóvil?”.<br />4. El administrador presiona “Eliminar”. (FA 1)<br />5. El sistema elimina el AUTOMÓVIL de la base de datos<br />6. El sistema muestra el mensaje se “Se ha eliminado el automóvil correctamente”. (EX 1)<br />7. Fin del Caso de Uso |
|     **Flujo alterno**     | **FA 1 - Presiona Cancelar**<br />1. El administrador presiona “Cancelar”<br />2. Fin del Caso de Uso |
|      **Excepciones**      | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base datos”.<br />2. Fin del Caso de Uso |
|    **Postcondiciones**    | Se elimina el automóvil de la base de datos                  |

## Diagrama de Robustez

![Robustez - Eliminar Automovil]()

## Diagrama de Secuencia
