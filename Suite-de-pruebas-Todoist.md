![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Implementacíon

El suite de pruebas automatizado se realizó con el framework de Cucumber que nos permite realizar BDT con la sintaxis Gherkin

La funcionalidad que automatizamos evitando caer en _flakt tests_ es:

## Funcionalidad _core_

+ Autenticación
+ Visualización de proyectos, ordenados por secciones y sus tareas | subtareas pendientes
+ Adminstración de Proyectos
   + Adición
   + Eliminación
+ Administración de Secciones (dentro de un proyecto)
   + Adición
   + Eliminación
+ Gestión de tareas | subtareas
   + Adición
   + Cambio de estado (Pendiente | Hecho)
   + Asociar una tarea a una tarea (subtareas)

La suite de pruebas (archivos .feature) esta en la ruta: https://github.com/jssosa10/parcial-pruebas/tree/master/todoist-web/features
