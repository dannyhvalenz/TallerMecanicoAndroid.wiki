## Descripcion del caso de uso

| **Nombre del Caso de Uso** | **Actualizar reparación**                                    |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Diana Laura Pajonares Trejo                                  |
| **Fecha de creación**      | 28 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador actualiza la reparación de un automóvil en específico |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador ha seleccionado un automóvil<br />- El administrador ha presionado “Reparaciones del automovil”<br />- El administrador ha seleccionado una reparación<br />- El administrador se encuentra en la ventana “Consultar reparación” |
| **Flujo normal**           | 1. El sistema recupera y muestra los datos de la REPARACIÓN (Tipo de reparación, kilometraje, costo, descripción de la falla y descripción del mantenimiento) (EX 1)<br />2. El administrador presiona “Modificar”<br />3. El sistema muestra la ventana “Actualizar Reparación”<br />4. El administrador modifica los datos<br />5. El administrador presiona “Actualizar Reparación” (FA 1)<br />6. El sistema valida los campos y actualiza REPARACIÓN en la base de datos (FA 2)  (EX 1)<br />7. El sistema muestra mensaje “Se ha actualizado la reparación en la base de datos ”<br />8. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - Presiona cancelar**<br />1. El administrador presiona Cancelar<br />2. Fin del caso de uso <br />**FA 2 - Campos vacíos**<br />1. El sistema muestra mensaje “Hay campos vacíos”<br />2. El sistema enfoca el primer campo vacío<br />3. Regresa al paso 1 |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se actualiza la reparación en la base de datos               |

## Diagrama de Robustez

![Robustez - Actualizar Reparacion]()

## Diagrama de Secuencia