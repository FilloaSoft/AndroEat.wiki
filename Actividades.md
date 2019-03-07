# Actividades
En esta página se describen las diferentes actividades de AndroEat. Se indican las tareas asociadas al ciclo de vida de cada actividad, así como la relación entre las diferentes actividades.

## Ciclo de vida

### Recetas (Home)
* onCreate: 
  * Conectar datos que no requieren de peticiones pesadas al servidor con sus representaciones visuales (como los botones de filtrar, etc).
* onStart:
* onResume:
  * Evaluar si las recetas del menú inicial están cacheadas
  * Realizar petición a la API de recetas para traer la información al usuario.
  * Conectar los datos recuperados con sus representaciones visuales.
* onPause:
* onStop:
  * Cachear resultado de recetas principales para evitar llamadas al servidor que ralentizan el flujo de ejecución de la aplicación en la ventana principal.
* onDestroy:

## Interacción