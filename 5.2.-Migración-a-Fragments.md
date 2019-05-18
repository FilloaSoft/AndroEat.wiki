## Migración de actividades a fragmentos

La existencia en la aplicación de un Bottom Navigation View ha marcado el flujo de desarrollo en lo que al uso de fragmentos y actividades se refiere.

La implementación clásica de una aplicación con este tipo de menú se fundamenta en lo siguiente:
 
* Uso de una actividad principal, en nuestro caso la MainActivity, en cuyo layout se define el BottomNavigationView y un FrameLayout, que será sustituido por los fragmentos.
* Las otras pantallas, accesibles desde el menú, o que requieran de su visualización, deben ser implementadas como fragmentos, en caso de AndroEat todas salvo la pantalla de escáner con la cámara abierta, que no necesitará el menú (aún no se ha implementado esta funcionalidad).
* Las interacciones entre los distintos fragmentos, por ejemplo, sustituir el fragmento de la lista de recetas por el de detalles de la misma al hacer click en un elemento de esa lista se lleva a cabo desde la actividad principal.
* Se ha hecho uso de un Fragment Manager, que permite la gestión de los distintos fragmentos para permitir, por ejemplo, navegar hacia atrás en la aplicación.