# Actividades
En esta página se describen las diferentes actividades de AndroEat. Se indican las tareas asociadas al ciclo de vida de cada actividad, así como la relación entre las diferentes actividades.

## Secuencia de actividades

Cada vez que un usuario inicie la aplicación, se cargará la pantalla de recetas.

<img src="https://i.imgur.com/n3E4dhC.png" width="30%">

En la parte inferior de todas las pantallas, el usuario siempre contará con un menú que le ofrecerá un acceso directo a:
* Recetas
* Cesta de la compra
* Recetas Favoritas
* Perfil

La relación entre las diferentes actividades se indica en el siguiente diagrama:


<img src="https://i.imgur.com/SKZunLG.png" width="100%">


## Ciclo de vida

### Recetas (Home)
* **onCreate**: 
  * Conectar datos que no requieren de peticiones pesadas al servidor con sus representaciones visuales (como los botones de filtrar, etc).
* **onStart**:
* **onResume**:
  * Evaluar si las recetas del menú inicial están cacheadas
  * Realizar petición a la API de recetas para traer la información al usuario.
  * Conectar los datos recuperados con sus representaciones visuales.
* **onPause**:
* **onStop**:
  * Cachear resultado de recetas principales para evitar llamadas al servidor que ralentizan el flujo de ejecución de la aplicación en la ventana principal.
* **onDestroy**:

### Resultado búsqueda:
* **onCreate**: 
  * Conectar datos que no requieren de peticiones pesadas al servidor con sus representaciones visuales.
* **onStart**:
* **onResume**:
  * Evaluar si la búsqueda está cacheada
  * Realizar petición al servidor indicando los parámetros de búsqueda y evaluar la respuesta del API.
  * Conectar los datos recuperados con sus representaciones visuales.
* **onPause**:
* **onStop**: 
  * Cachear búsqueda y resultado de la misma para evitar llamadas al servidor que ralentizan el flujo de ejecución de la aplicación.
* **onDestroy**:

### Detalles de receta:
* **onCreate**: 
  * Conectar datos que no requieren de peticiones pesadas al servidor con sus representaciones visuales, como los botones de ver pasos de receta, valorar, etc.
* **onStart**:
* **onResume**:
  * Realizar petición al servidor con el identificador de la receta seleccionada para recuperar su información detallada.
  * Conectar datos recuperados con sus representaciones visuales.
* **onPause**:
* **onStop**:
  * Persistir cambios con llamadas al API REST del servidor: en esta pantalla, haber marcado la receta como favorita o haberla puntuado
* **onDestroy**:

### Pasos de receta:
* **onCreate**: 
  * Conectar elementos con sus representaciones visuales, por ejemplo botones como el de marcar como favorito.
* **onStart**:
* **onResume**:
  * Comprobar caché
  * Realizar llamada al servidor para recuperar los pasos de una receta a partir de la misma. (Nota: Evaluar la posibilidad de cachear estos datos en el momento de recuperar los detalles de la receta, ya que en el API vienen en la misma petición. De ser así en esta pantalla solo leeríamos de la caché).
* **onPause**:
* **onStop**:
  * Persistir cambios como haber añadido la receta a favoritos.
* **onDestroy**:

### Recetas favoritas:
* **onCreate**: 
  * Conectar elementos con sus representaciones visuales, por ejemplo botones como el de desmarcar como favorito.
* **onStart**:
* **onResume**:
  * Realizar llamada al servidor para recuperar las recetas que el usuario ha marcado previamente como favoritas.
* **onPause**:
* **onStop**:
  * Persistir cambios en caso de que el usuario haya modificado sus favoritos.	
* **onDestroy**:

### Cesta de la compra:
* **onCreate**: 
  * Cargar interfaz
* **onStart**:
* **onResume**:
  * Cargar contenido actual de cesta o realizar llamada al servidor para cargar cesta almacenada en historial
* **onPause**:
  * Almacenar en caché los datos almacenados en la cesta
* **onStop**:
  * Persistir en base de datos las cestas que se hayan finalizado durante la ejecución
* **onDestroy**:

### Scanner:
* **onCreate**: 
  * Cargar interfaz
* **onStart**:
* **onResume**:
  * Iniciar cámara
  * Realizar llamada a API para identificar el producto o código de barras enfocado
* **onPause**:
  * Liberar cámara
* **onStop**:
* **onDestroy**:

### Detalles del producto:
* **onCreate**:
  * Cargar interfaz
* **onStart**:
* **onResume**:
  * Cargar información de producto en caché o detalles del producto identificado
* **onPause**:
  * Almacenar en caché información de los últimos productos identificados.
* **onStop**:
* **onDestroy**:

### Login:
* **onCreate**:
  * Cargar interfaz 
* **onStart**: 
* **onResume**:
  * Comprobar credenciales de usuario correctas con una llamada a BD.
* **onPause**:
  * Se guarda la sesión activa del usuario.
* **onStop**:
* **onDestroy**:

### Registro:
* **onCreate**: 
  * Cargar Interfaz
* **onStart**:
* **onResume**:
  * Llamada a BD guardando las credenciales del usuario.
* **onPause**:
  * Se guarda la sesión activa del usuario.
* **onStop**:
* **onDestroy**:

### Perfil de usuario:
* **onCreate**: 
  * Conectar elementos con sus representaciones visuales, por ejemplo botones de ajustes, compartir, etc.
* **onStart**:
* **onResume**:
  * Comprobar si la información del usuario está cacheada.
  * Realizar la llamada al servidor para recuperar la información personal del usuario, así como sus ajustes, historial de actividad y datos estadísticos.
* **onPause**:
* **onStop**:
* **onDestroy**:
### Edición perfil usuario:
* **onCreate**: 
  * Conectar elementos con sus representaciones visuales, por ejemplo formularios, botones de edición, etc.
* **onStart**:
* **onResume**:
  * Comprobar si la información del usuario está cacheada.
  * Realizar la llamada al servidor para recuperar la información personal del usuario, así como sus ajustes.
* **onPause**:
* **onStop**:
  * Persistir la información que haya modificado el usuario en su perfil.
* **onDestroy**: