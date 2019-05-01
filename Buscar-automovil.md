## Descripcion del caso de uso

| **Nombre del caso de uso** | **Buscar automovil**                                         |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Diana Laura Pajonares Trejo                                  |
| **Fecha de creación**      | 6 de abril del 2019                                          |
| **Fecha de modificación**  |                                                              |
| **Descripción**            | El administrador busca un automóvil                          |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- El administrador ha seleccionado un cliente<br />- El administrador ha presionado  Automóviles del Cliente<br />- El administrador se encuentra en la ventana “Visualizar automóviles” |
| **Flujo normal**           | 1. El administrador presiona la barra “Buscar automovil”<br />2. El sistema solicita el criterio de búsqueda<br />3. El administrador ingresa el criterio de búsqueda (FA 1)<br />4. El sistema recupera y muestra una lista con los AUTOMÓVIL que coincidan con el criterio de búsqueda (FA 2) (EX 1)<br />5. Fin del caso de uso |
| **Flujo alterno**          | **FA 1 - Presiona regresar**<br />1. El administrador presiona un punto de la pantalla que no forme parte de la barra de búsqueda<br />2. Fin del caso de uso<br />**FA 2 - No hay coincidencias**<br />1. El criterio de evaluación no tiene coincidencias<br />2. El sistema muestra mensaje “No hay coincidencias”<br />3. Fin del caso de uso |
| **Excepciones**            | **EX-1 Error de conexión**<br />1. El sistema muestra un mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | El sistema muestra una lista con los automóviles que coinciden con el criterio de búsqueda |

## Diagrama de Robustez

![Robustez - Buscar Automovil]()

## Diagrama de Secuencia
