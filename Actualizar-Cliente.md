## Descripcion de caso de uso

| **Nombre del Caso de Uso** | **Actualizar cliente**                                       |
| -------------------------- | ------------------------------------------------------------ |
| **Autor**                  | Daniela Hernández Valenzuela                                 |
| **Fecha de creación**      | 26 de marzo del 2019                                         |
| **Fecha de modificación**  |                                                              |
| **Descripción**            | El administrador actualiza un cliente del sistema            |
| **Actor(es)**              | Administrador                                                |
| **Precondiciones**         | El administrador ha iniciado sesiónEl administrador ha seleccionado un clienteEl administrador ha presionado modificar cliente |
| **Flujo normal**           | El sistema recupera y muestra los datos de CLIENTE (nombre, correo, teléfono, dirección y avatar)  (EX 1)El administrador modifica los datos de CLIENTE El administrador presiona “Actualizar Cliente” (FA 1)El sistema valida los campos y actualiza al CLIENTE en la base de datos (FA 2) (EX 1)El sistema muestra mensaje “Se ha actualizado al cliente en la base de datos ”Fin del caso de uso |
| **Flujos alternos**        | **FA 1 - Presiona regresar**El administrador presiona “Regresar”El sistema muestra la pantalla “Consultar Cliente”Fin del caso de uso **FA 2 - Campos vacíos**El sistema muestra mensaje “Hay campos vacíos”El sistema enfoca el primer campo vacíoRegresa al paso 2 |
| **Excepciones**            | **EX 1 - Error de conexión**El sistema muestra mensaje “Error de conexión con la base de datos”Fin del caso de uso |
| **Postcondiciones**        | Se actualiza al cliente en la base de datos                  |

## Diagrama de Robustez

![Robustez - Actualizar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Robustez/Robustez%20-%20Actualizar%20cliente.png)

## Diagrama de secuencia

![Secuencia - Actualizar Cliente](https://github.com/dannyhvalenz/TallerMecanicoAndroid/blob/master/Documentacion/Diagramas/Secuencia/Secuencia%20-%20Actualizar%20cliente.png)