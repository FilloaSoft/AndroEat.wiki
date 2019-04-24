En la presente página se definen los datos que AndroEat va a almacenar tanto en los dispositivos móviles como en lado del servidor RapidEat.

# Almacenamiento en dispositivos móviles

Para lograr un consumo razonable de información y no agotar las tarifas de datos de nuestros clientes, es muy importante dosificar las peticiones que nuestra herramienta realiza a través de la red. Una política a aplicar puede ser el almacenamiento local de información.

La aplicación AndroEat utiliza información estrechamente relacionada con los usuarios: información personal, dietas, alergias, recetas favoritas, etc. Toda esta información puede ser persistida en el propio dispositivo de usuario y así evitar tener que realizar una petición al servidor para obtenerla. Para este almacenamiento usaremos una base de datos SQLite.

## Datos a persistir

* Nombre de usuario y contraseña
* Información básica (email, peso, altura, fecha de nacimiento, etc.)
* Dieta
* Alergias o intolerancias
* Recetas favoritas

La herramienta AndroEat deberá estar preparada para poder manejar la información de varios usuarios en el caso de que el dispositivo que se utilice sea compartido por varias personas.

# Almacenamiento en servidor

El grueso de la información de la herramienta estará almacenada en el lado servidor, en una base de datos relacional MySQL. Por un lado tendremos persistir los mismos datos que se almacenan en los dispositivos móviles y mantenerlos sincronizados. Por otro, generaremos un registro de información que permita constituir un mapa del consumo alimentario de nuestros usuarios, que nos ayude a elaborar un perfil personal y nos permita mejorar nuestras recomendaciones de recetas.

## Datos a persistir

* Tablas de información de usuarios
** Usuario
** Información básica
** Recetas favoritas
** Cestas
** Códigos escaneados
** Alergias
** Dietas
* Tablas de recetas
** Recetas
** Pasos de receta
** Información nutricional de receta
** Ingredientes de receta
** Productos
** Composición de producto
** Información nutricional de producto

Las tablas nombradas tendrán un esquema de relaciones como el que se muestra a continuación: