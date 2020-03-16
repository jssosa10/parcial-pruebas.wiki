![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)
# Descripción app y arquitectura
RedReader, es una aplicacion que funciona como un cliente simple de Reddit, esta funciona con un patron ***Master-Detail*** y realiza multiples consultas http a los servicios de Reddit.

# Contexto de ejecución del proceso de pruebas
**Presupuesto**
Se estima un total de 8 horas / hombre para desarrollar una suite de pruebas adecuada para los objetivos del sprint (parcial). 

**infraestructura disponible** (Servidores locales) 

**Herramientas a usar**
Adb, ApkDecomplier, Calabash, ResembleJS

**Funcional o no funcional?**

La pruebas principalmente seran funcionales sin embargo se guardaran capturas de pantalla de el resultado de los flujos de ejecución para poder realizar pruebas de regresión visual del app modificada.


# Objetivo de proceso de pruebas

El objetivo en este sprint (parcial) es encontrar la mayor cantidad de bugs insertados en al app modificada, por lo tanto se debe desarrollar una suite de pruebas que permita detectar estos bugs.

# Funcionalidades

De acuerdo a los hallazgos de la exploración realizada al app [Exploración](https://github.com/jssosa10/parcial-pruebas/wiki/Pruebas-exploratorias-RedReader) las funcionalidades a probar deben ser las siguientes.

* Ir a la sección de cuenta.
* Ir a la sección de temas.
* Observar subreddits suscritos.
* Ir a la pagina principal.
* Ir a todos los subreddits.
*  Ir a la sección ***acerca de*** de la aplicación 
* Observar la sección de Novedades.
* Fijar un subreddit desde el home de la aplicacón.
* Quitar un subreddit fijado desde el detalle de este.

# Tipos y niveles de pruebas
A este corte las pruebas serán de  tipo BDT/End2End desde un nivel de pruebas aceptación / sistema

|         | Aceptación | Sistema | Integración | Unitaria |
|---------|:----------:|:-------:|:-----------:|:--------:|
| BDT/End2End |     ✔️     |    ✔️  |             |          |

Además se realizara un proceso de regresión tanto en ambito de funcionalidades como en ambito visual.

