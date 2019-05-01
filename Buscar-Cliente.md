## Descripcion del Caso de Uso

| Nombre del caso de uso | **Buscar cliente**                                           |
| ---------------------- | ------------------------------------------------------------ |
| Autor                  | Rubén Raúl Hernández Mac-kinley                              |
| Fecha de creación      | 28 de marzo de 2019                                          |
| Fecha de modificación  | 6 de abril del 2019                                          |
| Descripción            | El administrador busca a un cliente en específico por su nombre |
| Actor(es)              | El administrador                                             |
| Precondiciones         | - El administrador ha iniciado sesión<br />- El administrador se encuentra en la ventana “Visualizar clientes” |
| Flujo normal           | 1. El administrador presiona la barra “Buscar Cliente” <br />2. El sistema solicita el criterio de búsqueda<br />3. El administrador ingresa el criterio de búsqueda (FA 1)<br />4. El sistema recupera y muestra una lista con los datos de los CLIENTE que coinciden con el criterio de búsqueda (EX 1) (FA 2)<br />5. Fin de caso de uso |
| Flujo alterno          | **FA 1 - Presiona regresar**<br />1. El administrador presiona fuera de la barra de búsqueda<br />2. Fin del caso de uso <br />**FA 2 - No hay coincidencias**<br />1. El sistema muestra mensaje “No hay coincidencias”<br />2. Fin del caso de uso |
| Excepciones            | **EX 1 - Error de conexión**<br />1. El sistema muestra un mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
| Postcondiciones        | El sistema muestra una lista con los clientes que coinciden con el criterio de búsqueda |

## Diagrama de Robustez

![Robustez - Buscar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Robustez/Robustez%20-%20Buscar%20Cliente.png)

## Diagrama de Secuencia

![Secuencia - Buscar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Secuencia/Secuencia%20-%20%20Buscar%20Cliente.png)