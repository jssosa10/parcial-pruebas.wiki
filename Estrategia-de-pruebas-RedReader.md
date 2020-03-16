![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)
# Descripción app y arquitectura
**RedReader**, es una aplicación que funciona como un cliente simple de **Reddit**. Ésta app presenta un patron de diseño ***Master-Detail*** y realiza múltiples consultas **_http_** a los servicios de **Reddit**.

# Contexto de ejecución del proceso de pruebas
**Presupuesto**
Se estima un total de 8 horas / hombre para desarrollar una suite de pruebas adecuada para los objetivos del sprint (parcial). 

**infraestructura disponible** (Servidores locales) 

**Herramientas a usar**
Adb, ApkDecomplier, Calabash, ResembleJS

**Funcional o no funcional?**

La pruebas principalmente serán funcionales, sin embargo se guardarán capturas de pantalla del resultado de los flujos de ejecución para poder realizar pruebas de regresión visual de la app modificada.


# Objetivo de proceso de pruebas

El objetivo en este sprint (parcial) es encontrar la mayor cantidad de bugs insertados en la app modificada, por lo tanto se debe desarrollar una suite de pruebas que permita detectar estos bugs.

# Funcionalidades

De acuerdo a los hallazgos de la exploración realizada al app [Exploración](https://github.com/jssosa10/parcial-pruebas/wiki/Pruebas-exploratorias-RedReader) las funcionalidades a probar deben ser las siguientes.

* Ir a la sección de cuenta.
* Ir a la sección de temas.
* Observar los subreddits suscritos.
* Ir a la página principal.
* Ir a todos los subreddits.
*  Ir a la sección ***acerca de*** de la aplicación 
* Observar la sección de Novedades.
* Fijar un subreddit desde el home de la aplicacón.
* Quitar un subreddit fijado desde el detalle de éste.

# Tipos y niveles de pruebas
Las pruebas serán de  tipo BDT/E2E desde un nivel de pruebas de  aceptación / sistema.

|         | Aceptación | Sistema | Integración | Unitaria |
|---------|:----------:|:-------:|:-----------:|:--------:|
| BDT/E2 |     ✔️     |    ✔️  |             |          |

Además, se realizará un proceso de regresión tanto en el ámbito de las funcionalidades como en el ámbito visual.

