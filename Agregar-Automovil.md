## Descripcion del Caso de Uso

| **Nombre del Caso de Uso** | **Agregar automóvil**                                        |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Rubén Raúl Hernández Mac-Kinley                              |
| **Fecha de creación**      | 26 de marzo del 2019                                         |
| **Fecha de modificación**  | 6 de abril del 2019                                          |
| **Descripción**            | El administrador agrega un automóvil al sistema.             |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | - El administrador ha iniciado sesión<br />- Se ha seleccionado un cliente<br />- El administrador se encontraba en la ventana “Ver automóviles del cliente”<br />- El administrador ha presionado “Agregar” |
| **Flujo normal**           | 1. El sistema solicita los datos de AUTOMÓVIL (Matrícula, marca, modelo, línea, color)<br />2. El administrador ingresa los datos solicitados<br />3. El administrador presiona "Agregar Automóvil" (FA 1)<br />4. El sistema valida los campos y guarda el AUTOMÓVIL en la base de datos (FA 2)  (EX 1)<br />5. El sistema muestra mensaje "Se ha registrado el automóvil en la base de datos"<br />6. Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - Presiona regresar**<br />1. El administrador presiona “Regresar”<br />2. Fin del caso de uso <br />**FA 2 - Campos vacíos**<br />1. El sistema muestra mensaje “Hay campos vacíos o inválidos”<br />2. El sistema enfoca el primer campo vacíoRegresa al paso 2 |
| **Excepciones**            | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| **Postcondiciones**        | Se registra el automóvil en la base de datos                 |

## Diagrama de Robustez

![Robustez - Agregar Automovil](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Robustez/Robustez%20-%20Agregar%20Automovil.png)

## Diagrama de Secuencia

![Secuencia - Agregar Automovil](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Secuencia/Secuencia%20-%20Agregar%20Automovil.png)