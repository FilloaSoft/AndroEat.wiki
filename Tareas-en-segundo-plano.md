# Actividades con tareas en segundo plano

En esta página se detallan brevemente las diferentes actividades que precisarán de la realización de tareas en segundo plano.

## Recetas (Home)
Para poder mostrar esta actividad será necesario obtener las imágenes de las diferentes recetas que se deseen mostrar. Estas podrían ser totalmente aleatorias u obtenidas en función de las preferencias del usuario, si está registrado y con la sesión iniciada en el dispositivo.

## Escáner
Desde la actividad de escáner se realizará una llamada a la API de identificación del producto. En función de la respuesta se redigirirá al usuario a los resultados de producto o se mostrará un mensaje de error y se cargará de nuevo la actividad del escáner.

## Detalles de receta
Al seleccionar una receta en concreto se descargarán los detalles pertinentes del servidor o mediante una llamada a la API adecuada, siempre que no estén ya disponibles localmente.

## Buscar recetas
Al realizar una búsqueda de recetas será necesario hacer llamadas al servidor o a la API correspondiente, según corresponda, y este proceso podría conllevar cierto tiempo antes de poder mostrar los resultados.

## Recetas favoritas
Cuando un usuario registrado acceda a sus recetas favoritas se comprobará estas ya han sido sincronizadas y están cacheadas localmente. En caso contrario será necesario realizar una petición al servidor para recuperar esta información. Por ejemplo al hacer uso de un dispositivo diferente al habitual.

## Login
En esta actividad se realizará una llamada a nuestro servidor para recuperar los datos del usuario cuando inicie sesión. Estos datos se mantendrán cacheados, por lo que no será necesario realizarlo en cada ejecución de la aplicación.