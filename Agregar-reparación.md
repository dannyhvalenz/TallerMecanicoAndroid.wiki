## Descripcion del caso de uso

| **Nombre del Caso de Uso** | **Agregar reparación**                                       |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Diana Laura Pajonares Trejo                                  |
| **Fecha de creación**      | 28 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador agrega una nueva reparación de un automovil especifico. |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador ha seleccionado un automóvil<br />- El administrador ha presionado “Reparaciones del automovil”<br />- El administrador se encuentra en la ventana “Visualizar reparaciones” |
| **Flujo normal**           | 1. El administrador presiona “Agregar reparación”<br />2. El sistema solicita los datos de REPARACIÓN (Tipo de reparación, kilometraje, costo, descripción de la falla y descripción del mantenimiento) <br />3. El administrador ingresa los datos solicitados<br />4. El administrador presiona “Agregar Reparación” (FA 1) <br />5. El sistema valida los campos y guarda la REPARACIÓN en la base de datos (FA 2)  (EX 1)  <br />6. El sistema muestra mensaje “Se ha registrado la reparación en la base de datos ”<br />7. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - Presiona regresar**<br />1. El administrador presiona “Regresar”<br />2. Fin del caso de uso<br />**FA 2 - Campos vacíos**<br />1. El sistema muestra mensaje “Hay campos vacíos”<br />2. El sistema enfoca el primer campo vacío<br />3. Regresa al paso 3 |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se registra la reparación en la base de datos                |

## Diagrama de Robustez

![Robustez - Agregar Reparacion]()

## Diagrama de Secuencia