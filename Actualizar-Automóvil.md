## Descripcion del caso de uso

| **Nombre del Caso de Uso** | **Actualizar automóvil**                                     |
| -------------------------- | :----------------------------------------------------------- |
| **Autor**                  | José Luis Parada Cruz                                        |
| **Fecha de creación**      | 27 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador actualiza los datos del automóvil           |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador ha seleccionado un automóvil<br />- El administrador se encuentra en la ventana “Consultar automóvil” |
| **Flujo normal**           | 1. El sistema recupera y muestra los datos del AUTOMÓVIL (EX 1)<br />2. El administrador modifica los datos (FA 1)<br />3. El administrador presiona “Actualizar Automóvil”. <br />4. El sistema valida los campos y guarda los cambios del AUTOMÓVIL en la base de datos. (FA2) (EX1)<br />5. El sistema el mensaje “Se ha actualizado el automóvil correctamente”. <br />6. Fin de caso de uso. |
| **Flujos alternos**        | **FA 1 - Presiona Regresar**<br />1. El administrador presiona “Regresar”<br />2. Fin del caso de uso <br />**FA 2 - Campos vacíos**<br />1. El sistema muestra mensaje de “Campos vacíos”.<br />2. El sistema enfoca que primer campo vacío<br />3. Regresa al paso 2 |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”.<br />2. Fin del caso de uso. |
| **Postcondiciones**        | Se actualizan los datos del automóvil en la base de datos    |

## Diagrama de Robustez

![Robustez - Actualizar Automovil]()

## Diagrama de Secuencia
