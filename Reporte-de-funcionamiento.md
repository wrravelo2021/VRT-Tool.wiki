## Funcionamiento

Para la plataforma se crea un proyecto base en React y NodeJS de los cuales se utiliza Puppeteer para acceder al portal https://wrravelo2021.github.io/ColorPalette/, hacer click en el botón de generar reporte y tomar un pantallazo antes y despues de esta acción. Finalmente se utiliza ResembleJS para comparar los pantallazos, de esta comparación se presentan los siguientes datos:

 - **Mismatch Percentage:** Porcentaje de diferencia visual entre imágenes.
 - **Is Same Dimensions:** Determina si tienen las mismas dimensiones las imágenes.
 - **Width Difference:** Diferencia en ancho de las imágenes.
 - **Height Difference:** Diferencia en alto de las imágenes.

## Preview en GIF

![Tool preview](https://media.giphy.com/media/tJeGw5sr9PyCDxQbYi/giphy.gif)

