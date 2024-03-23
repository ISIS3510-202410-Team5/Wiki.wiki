# Firebase

Firebase Authentication proporciona servicios de backend, SDK fáciles de usar, y bibliotecas UI pre-construidas para autenticar a los usuarios en la app. Soporta la autenticación usando contraseñas, números de teléfono, proveedores de identidad federada como Google, Facebook y Twitter, y más. En este caso unicamente utilizamos la autenticacion de correo con contraseña, y no utilizamos ninguna de las bibliotecas preconstruidas de UI unicamente utilizamos los SDK.

El proceso comienza cuando un usuario decide registrarse o iniciar sesión en la app. El usuario puede ingresar su correo electrónico y contraseña para iniciar la sesion o puede abrir la vista Sign Up para realizar todo el proceso de registro de usuario. Firebase gestiona todo el proceso de autenticación, incluyendo la verificación de las credenciales y la gestión de las sesiones de usuario.

La autenticación de usuarios es un componente crucial en el Analytics pipeline, ya que permite la segmentación de datos basada en la identidad del usuario y el comportamiento de la sesión. Aquí está cómo se integra:

-Recolección de Datos Autenticados: Cuando un usuario inicia sesión, la autenticación de Firebase proporciona un identificador único para cada usuario. Este ID se puede utilizar para recolectar y asociar actividades de usuario específicas con su cuenta, enriqueciendo los datos de análisis.

-Enriquecimiento de Datos: La información del perfil del usuario autenticado, como el correo electrónico o el proveedor de identidad, puede enriquecer los datos analíticos, permitiendo una segmentación y análisis más detallados.

-Almacenamiento y Análisis: Los datos de los usuarios autenticados, junto con sus acciones dentro de la aplicación, se almacenan y analizan para entender mejor el comportamiento del usuario, mejorar la experiencia del usuario, y personalizar las interacciones con la app.

# Diagrama:

![Pipeline drawio](https://github.com/ISIS3510-202410-Team5/Wiki/assets/78151198/1813a7a6-e698-4eb4-9b66-bc9c2bc2b71a)
![Pipeline drawio](https://github.com/ISIS3510-202410-Team5/Wiki/assets/78151198/2629d323-83ba-4302-b668-1a173571286a)




