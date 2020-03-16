![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Bugs Encontrados.


1. La aplicación modificada presenta un borde rosado y no rojo.
2. No funciona la opción cuenta.
3. La opción de temas presenta la funcionalidad de la opción cuenta.
4. No se encuentran los subreddits suscritos en la pantalla de home.
5. La opción "Página principal" redirecciona a la funcionalidad de "Todo sobre los subreddits"
6. La opción "Todos los subreddits" redirecciona a la funcionalidad de"Página principal"
7. En la sección About el orden de los ítems no concuerda con el presentado en la app original
8. Al ingresar a novedades, la aplicación se crashea.
9. No se encuentra la opción de "Fijar al menú principal" al seleccionar un subreddit en el home.
10. No se encuentra la opción de "Quitar del menú principal" al "Fijar al menú principal" un subreddit desde un subreddit.

## Recreación de resultados.

Las pruebas se realizaron utilizando Calabash por que la definición de las pruebas son lo suficientemente explicatiavs y a partir de estas es posible replicar los resultados. las pruebas se encuentran descritas en [pruebas](https://github.com/jssosa10/parcial-pruebas/blob/master/features/my_first.feature).

# Resultados pruebas.

## Pruebas positivas en app original.

![pruebas positivas](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/pruebas_ok_limpia.png)

## Pruebas negativas en app modificada.

![pruebas negativas](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/Pruebas_fail_modificada.png)

## Difernecias En GUI.
### Diferencia Home
![diff0](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/diff.png)

### Diferencia Fijar SubReddit

![diff1](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/diff-2.png)

### Diferencias Acerca de

![diff2](https://github.com/jssosa10/parcial-pruebas/blob/master/common/images/movil/diff-1.png)

## ScreenShots escenarios

Los screenshots del resultado de los escenarios sobre el app original se encuentran en la [carpeta](https://github.com/jssosa10/parcial-pruebas/tree/master/common/images/movil/screenshots_limpia) y los
screenshots sobre el app modificada se encuentran en la [carpeta](https://github.com/jssosa10/parcial-pruebas/tree/master/common/images/movil/screenshots_modificada).

