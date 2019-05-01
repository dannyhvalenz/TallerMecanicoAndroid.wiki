## Descripción del caso de uso

|  Nombre del Caso de Uso   | **Iniciar Sesión**                                           |
| :-----------------------: | ------------------------------------------------------------ |
|         **Autor**         | Daniela Hernández Valenzuela                                 |
|   **Fecha de creación**   | 26 de marzo del 2019                                         |
| **Fecha de modificación** |                                                              |
|      **Descripción**      | El administrador ingresa al sistema                          |
|       **Actor(es)**       | Administrador                                                |
|    **Precondiciones**     | El administrador está registrado en el sistema               |
|     **Flujo normal**      | 1. El sistema solicita usuario y contraseña<br />2. El administrador ingresa sus datosEl administrador presiona “Iniciar Sesión”<br />3. El sistema valida los campos (FA 1) (FA 2) (EX 1)<br />4. El sistema muestra la ventana “Visualizar Clientes”<br />5. Fin del caso de uso |
|    **Flujos alternos**    | **FA 1 - Datos inválidos**<br />1. El sistema muestra mensaje “Usuario o contraseña incorrectos”<br />2. Regresa al paso 1 <br />**FA 2 - Campos vacíos**<br />1. El sistema muestra mensaje “Hay campos vacios”<br />2. Regresa al paso 1 |
|      **Excepciones**      | **EX 1 - Error de conexión**<br />1. El sistema muestra mensaje “Error de conexión con la base de datos”<br />2. Fin del caso de uso |
|    **Postcondiciones**    | El administrador ingresa la ventana “Visualizar Clientes”    |

## Diagrama de Robustez

![Robustez - Iniciar Sesion](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Robustez/Robustez%20-%20Iniciar%20Sesion.png)


## Diagrama de Secuencia

![Secuencia - Iniciar Sesion](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Secuencia/Secuencia%20-%20Iniciar%20Sesion.png)