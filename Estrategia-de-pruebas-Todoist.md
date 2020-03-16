![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción

Todoist es una herramienta de gestión de tareas **multiplataforma** (tiene un sitio web así como aplicación móvil para Android y iOS) que se basa en una estructura visual simple y ágil que garantiza ser fácil de usar y familiarizar.

Esta estrategia de pruebas tiene un alcance únicamente de la plataforma web de Todoist (nuestra AUT)

Esta estrategia de pruebas esta pensada para un equipo de pruebas que NO participo en el desarrollo de la herramienta por lo que primero debe explorar para encontrar la funcionalidad adecuada para automatizar sus pruebas End2End .

# Recursos

## Presupuesto

Se utilizaran **recursos propios** del equipo de trabajo como:

   + Equipo de computo (Windows 10 32bits)
   + Herramientas de software para la ejecución de pruebas exploratorias y pruebas automatizadas End2End .

Se cuenta con un integrante (recurso humano) para las pruebas exploratorias y pruebas automatizadas End2End de Todoist

## Tiempo disponible

El recurso humano cuenta con **8 horas** para la implementacíon de estas pruebas (exploratorias y automatizadas) por lo que se hace la siguiente planeación:

   + 4 horas serán usadas para realizar pruebas de exploracion y documentar evidencia de la funcionalidad
   + 3 horas serán usadas para generar script de automatización de las funcionalidades encontradas en la exploracion
   + 1 hora sera usada para ajustar el script de pruebas a través de varias ejecuciones buscando evitar _flaky tests_

## Herramientas a usar

Se utilizará el explorador Chrome para realizar pruebas exploratorias.

La herramienta para pruebas automatizadas End2End sera el framework de pruebas Cucumber a ejecutar en el equipo propio (Windows 10).

Locamente se utilizará como herramienta para escribir el script a Visual Studio Code 

# Objetivos trazados

   + Identificar la funcionalidad principal proporcionada por Todoist a través de una prueba exploratoria
   + Generar un script de automatización de pruebas de la funcionalidad identificada

# Tipos y niveles de pruebas del ámbito estrategia de pruebas

A continuación

|              | Aceptación | Sistema | Integración | Unitaria |
|--------------|:----------:|:-------:|:-----------:|:--------:|
| Esploratoria |            |   ✔️   |             |          |
| End2End(BDT) |     ✔️     |    ✔️  |             |          |
|              |            |         |             |          |

***
# Funcionalidad

A continuación se proyecta la **funcionalidad encontrada** en las pruebas exploratorias

+ Registro
+ Autenticación
+ Visualización de proyectos, ordenados por secciones y sus tareas | subtareas pendientes
+ Adminstración de Proyectos
   + Adición
   + Edición
   + Eliminación
+ Administración de Secciones (dentro de un proyecto)
   + Adición
   + Edición
   + Eliminación
+ Gestión de tareas | subtareas
   + Adición
   + Edición
   + Eliminación
   + Cambio de estado (Pendiente | Hecho)
   + Programar para una fecha
   + Priorizar
   + Asociar una tarea a una tarea (subtareas)

Estas funcionalidades son la base para realizar el [[Suite de Pruebas Todoist]]