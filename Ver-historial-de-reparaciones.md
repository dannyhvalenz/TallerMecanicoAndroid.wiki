## Descripcion del caso de uso

| **Nombre del Caso de Uso** | **Ver historial de reparaciones**                            |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Edgar Ramón Gonzalez Contreras                               |
| **Fecha de creación**      | 27 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador consulta el historial de reparaciones de un automóvil determinado. |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador ha seleccionado un automóvil<br />- El administrador se encuentra en la ventana “Automóvil” |
| **Flujo normal**           | 1. El administrador ha presionado “Reparaciones del automovil” (FA 1)<br />2. El sistema muestra la ventana “Historial de reparacion del automovil”<br />3. El sistema recupera y muestra en forma de lista los datos de las REPARACION (Tipo de reparación, kilometraje, costo, descripción de la falla y descripción del mantenimiento) (EX 1).<br />4. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - Presiona botón de regreso** <br />1. El administrador presiona regresar<br />2. El sistema muestra la ventana “Visualizar automóviles”<br />3. Fin de caso de uso. |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se muestra el historial de reparaciones de un automóvil.     |

## Diagrama de Robustez

![Robustez - Ver historial de reparaciones]()

## Diagrama de Secuencia