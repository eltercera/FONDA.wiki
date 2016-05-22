|[2 Arquitectura](DAS\ 2\ Arquitectura)|[Índice](DAS\ Index)|[4 Vistas de Casos de Uso](DAS\ 4\ Vistas\ de\ Casos\ de\ Uso)|
|-------------------|-------------------|-------------------------------|
------------------------------------------------------------------------

# 3 Objetivos y Limitaciones de la Arquitectura

##### 1. Desarrollo
* Ambas aplicaciones deben ser desarrollado bajo un entorno Web.
* El diseño de cada componente se realizara utilizando el diagrama de clases y diagrama de secuencia en formato UML y el mapeo ORM para el esquema de bases de datos.
* El diseño del sistema debe ser unificado (un solo diseño por aplicación).
* Las aplicaciones serán desarrolladas utilizando el paradigma de programación orientada a objetos.
* Se utilizara el servicio gitHub para el control de versiones del sistema.
* Se desarrollaran pruebas unitarias para evaluar el funcionamiento correcto de los procesos.
* La comunicación entre las aplicaciones BackOffice y FrontOffice será por medio de servicios Web.

##### 2. BackOffice

Será implementado con el lenguaje C#, por medio del IDE de desarrollo Visual Studio, elaborando un portal Web para la gestión de restaurantes que optimice los procesos del negocio vinculados a:

* Modulo de ingreso y gestión de usuarios y seguridad.
*  Modulo para la gestión de restaurantes, numero de comensales, mesas y geoposición.
* Modulo para la gestión del menú y recomendaciones del dıa junto con los precios del restaurante.
* Modulo para la gestión de la caja del restaurante.

##### 3. WebService

Deberá ejecutarse en el BackOffice como un proceso del sistema (BackEnd) bajo la arquitectura de REST para ofrecer los servicios y el acceso a datos del sistema, tanto para el FrontOffice como al BackOffice, siendo el medio de comunicación entre ambas aplicaciones.

##### 4. FrontOffice

Se elaborara una aplicación para la plataforma Android a través del IDE nativo, Android Studio, esta automatizara los procesos del negocio y ofrecerá los siguientes servicios:

* Registro de usuario y autenticación.
* Modulo para la gestión de restaurantes favoritos.
* Modulo para la búsqueda de restaurante por filtros o sugerencias.
* Modulo para la gestión de reserva de mesa y arrivo al restaurante.
* Modulo para la gestión y pago de la orden.

##### 5. Seguridad

* Para ambas aplicaciones, el acceso al sistema será únicamente con la comprobación de la cuenta de usuario, también se implementara un sistema de confirmación de la cuenta a través de un token de activación para el ingreso en el FrontOffice.

* Control y autorización de los recursos a que acceden los procesos implementados.(Abstracción de los procesos)

##### 6. Persistencia

Para la persistencia de los datos se utilizara el gestor de base de datos Microsoft SQL server, con la implementación del mapeo objeto-relacional (ORM)

------------------------------------------------------------------------
|[2 Arquitectura](DAS\ 2\ Arquitectura)|[Índice](DAS\ Index)|[4 Vistas de Casos de Uso](DAS\ 4\ Vistas\ de\ Casos\ de\ Uso)|
|-------------------|-------------------|-------------------------------|

