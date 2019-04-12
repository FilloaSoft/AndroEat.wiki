En esta página se explican los cambios llevados a cabo para integrar la autenticación con Google en nuestra aplicación.
Cabe destacar que no realizamos la integración de la geolocalización, pues no la necesitaremos.

# Configuración de Firebase
En primer lugar, creamos el proyecto FilloaSoft en la consola de Firebase. 

<img src="https://i.imgur.com/9O2kYIU.png" width="100%">

*Firebase Auth es un servicio que puede autenticar los usuarios utilizando únicamente código del lado del cliente. Además, incluye un sistema de administración de usuarios, por el cual se puede habilitar la autenticación de usuarios con email y contraseña que se almacenarán en Firebase.*


A continuación, agregamos Firebase a nuestra aplicación Android, descargándonos el fichero "google-services.json" con la clave SHA1 de la misma, permitiendo así que esta se conecte y enlace con Firebase al ser ejecutada. Añadimos también las dependencias necesarias en build.gradle del proyecto y de app, así como el ID del cliente para establecer dicha conexión.

<img src="https://i.imgur.com/ifusmUM.png" width="100%">

# Autenticación mediante el acceso con Google en Android

Una vez añadidas las dependencias, procedemos a añadir el código necesario para la autenticación, mediante los objetos **GoogleSignInOptions**, (en donde insertamos el requestIdToken, es decir el ID de cliente de nuestro servidor, de OAuth2.0), y **FirebaseAuth**, el cual nos devolverá la sesión actual.
Añadimos también los métodos necesarios para el SignIn con Google, la autenticación con Firebase, y el SignOut de ambas.

# Administración de usuarios en Firebase

Mediante la llamada a *FirebaseAuth.getInstance().getCurrentUser()* obtenemos la sesión activa del *FirebaseUser* actual. Gracias a ello podemos extraer todos los campos del mismo que nos interesen.
En nuestro caso hemos decidido extraerlos y persistirlos en Base de Datos como usuario interno de la aplicación, pudiendo así tener un perfil asociado.


<img src="https://i.imgur.com/UbZ4gCR.png" width="100%">

 Como podemos observar en la imagen, el acceso de los diferentes usuarios de Gmail a nuestra aplicación aparece en la consola de Firebase.

# Pantallas relacionadas
<img src="https://i.imgur.com/mF7qAFc.jpg" width="50%">

<img src="https://i.imgur.com/O6t7LnC.jpg" width="50%">

# Configuración necesaria durante desarrollo

Finalmente cabe mencionar que durante desarrollo, cada desarrollador debe asociar su clave SHA1 generada con un generador de claves a su IDE android-studio, y añadirla en la consola de Firebase, para que la aplicación se conecte a Firebase al ser ejecutada.


