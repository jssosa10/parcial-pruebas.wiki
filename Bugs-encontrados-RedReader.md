![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Bugs Encontrados.


1. La aplicación modificada presenta un borde rosado y no rojo.
2. No funciona la opción cuenta.
3. La opción de temas presenta la funcionalidad de la opción cuenta.
4. No se encuentran los subreddits suscritos en la pantalla de home.
5. La opción "**Página principal**" redirecciona a la funcionalidad de "**Todo los subreddits**"
6. La opción "**Todos los subreddits**" redirecciona a la funcionalidad de"**Página principal**"
7. En la sección About el orden de los ítems no concuerda con el presentado en la app original
8. Al ingresar a novedades, la aplicación se crashea.
9. No se encuentra la opción de "**Fijar al menú principal**" al seleccionar un subreddit en el home.
10. No se encuentra la opción de "**Quitar del menú principal**" al "Fijar al menú principal" un subreddit desde un subreddit.

## Recreación de resultados.

Las pruebas se realizaron utilizando _**Calabash**_ por lo que la definición de las pruebas es lo suficientemente explicativa y a partir de ésta es posible replicar los resultados. Las pruebas se encuentran descritas en [pruebas](https://github.com/jssosa10/parcial-pruebas/blob/master/features/my_first.feature).

# Resultados de las pruebas.

## Pruebas positivas en la app original.

![pruebas positivas](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/pruebas_ok_limpia.png)

## Pruebas negativas en la app modificada.

![pruebas negativas](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/Pruebas_fail_modificada.png)

## Difernecias En GUI.
### Diferencia Home
![diff0](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/diff.png)

### Diferencia Fijar SubReddit

![diff1](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/diff-2.png)

### Diferencias Acerca de

![diff2](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/diff-1.png)

## ScreenShots escenarios

Los screenshots del resultado de los escenarios sobre la app original se encuentran en la [carpeta](https://github.com/jssosa10/parcial-pruebas/tree/master/common/images/movil/screenshots_limpia) y los screenshots sobre la app modificada se encuentran en la [carpeta](https://github.com/jssosa10/parcial-pruebas/tree/master/common/images/movil/screenshots_modificada).

