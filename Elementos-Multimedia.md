# Cámara

En la aplicación se hace uso de la cámara del dispositivo móvil para la identificación de productos, que podrán ser agregados a la cesta de la compra.

Para poder emplear correctamente esta funcionalidad serán necesarias las siguientes comprobaciones:
1. Al iniciar la aplicación, se verificará que la cámara del dispositivo está disponible.
2. Cuando se pulse el botón de escaneado será necesario solicitar permiso de acceso al uso de la cámara.
   * Si el usuario deniega el permiso se permanecerá en la misma activity y se mostrará el siguiente mensaje: > Se necesitan permisos para acceder a la sección de escaneado de productos.
   * Si el usuario concede el permiso se pasará a la pantalla de escaneado, desde donde podrá llevarse a cabo el reconocimiento del producto enfocado por la cámara. 
