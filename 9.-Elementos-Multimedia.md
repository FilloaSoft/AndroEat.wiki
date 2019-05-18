En esta página se indican los elementos multimedia que se emplearán en AndroEat.

En este caso en concreto se detallará el uso de la cámara, puesto que es el único elemento multimedia identificado como necesario para el funcionamiento definido para la aplicación.

# Cámara

La cámara se empleará para la identificación de productos, que podrán ser agregados a la cesta de la compra, mediante su código de barras o mediante una foto que será enviada a un servidor central para su análisis y reconocimiento del producto.

Para poder emplear correctamente esta funcionalidad serán necesarias las siguientes comprobaciones:
1. Al iniciar la aplicación, se verificará que la cámara del dispositivo está disponible.
2. Cuando se pulse el botón de escaneado será necesario solicitar permiso de acceso al uso de la cámara:
   * Si el usuario deniega el permiso se permanecerá en la misma pantalla y se mostrará el siguiente mensaje: 
     *"Se necesitan permisos para acceder a la sección de escaneado de productos*.
   * Si el usuario concede el permiso se pasará a la pantalla de escaneado, desde donde podrá llevarse a cabo el reconocimiento del producto enfocando su código de barras con la cámara. 