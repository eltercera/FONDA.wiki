|[2 Arquitectura](DAS\ 2\ Arquitectura)|[Índice](DAS\ Index)|[4 Vistas de Casos de Uso](DAS\ 4\ Vistas\ de\ Casos\ de\ Uso)|
|-------------------|-------------------|-------------------------------|
------------------------------------------------------------------------

# 3 Objetivos y Limitaciones de la Arquitectura

##### 1. Desarrollo
* El diseño de cada componente se realizara utilizando el diagrama de clases y diagrama de secuencia en formato UML y el mapeo ORM para el esquema de bases de datos.
* El diseño del sistema debe ser unificado (un solo diseño por aplicación).
* Las aplicaciones serán desarrolladas utilizando el paradigma de programación orientada a objetos.
* Se utilizara el servicio GitHub para el control de versiones del sistema.
* Se desarrollaran pruebas unitarias de los procesos desarrollados.
* La comunicación entre las aplicaciones BackOffice y FrontOffice será por medio de servicios Web.

##### 2. BackOffice

Será implementado con el lenguaje C# con el uso .NET WebForms como Framework de desarrollo para elaborar un portal Web para la gestión de restaurantes que optimice los procesos del negocio vinculados a:

* Módulo de ingreso y gestión de usuarios y seguridad.
* Módulo para la gestión de restaurantes, numero de comensales, mesas y geoposición.
* Módulo para la gestión del menú y recomendaciones del dıa junto con los precios del restaurante.
* Módulo para la gestión de la caja del restaurante.

##### 3. BackEnd

Será implementado con el lenguaje C# con el uso .NET Web API como Framework de desarrollo para implementar un servicio web tipo RESTFULL que permita la interacción entre el FrontOffice y los datos del sistema.

##### 4. FrontOffice

Se elaborará una aplicación nativa Android para la dispositivos móviles, esta automatizará los procesos del negocio y ofrecerá los siguientes servicios:

* Registro de usuario y autenticación.
* Módulo para la gestión de restaurantes favoritos.
* Módulo para la búsqueda de restaurante por filtros o sugerencias.
* Módulo para la gestión de reserva de mesa y arrivo al restaurante.
* Módulo para la gestión y pago de la orden.

##### 5. Seguridad

Para el sistema en general, el acceso será únicamente con la comprobación de la cuenta de usuario, también se implementará un sistema de confirmación de la cuenta a través de un token de activación para el ingreso en el FrontOffice.

##### 6. Persistencia

Está compuesta por un sistema gestor de bases de datos (SGBD) como almacén principal de datos, y archivos que contendrán información de ciertas entidades específicamente usados en FrontOffice como caché.

------------------------------------------------------------------------
|[2 Arquitectura](DAS\ 2\ Arquitectura)|[Índice](DAS\ Index)|[4 Vistas de Casos de Uso](DAS\ 4\ Vistas\ de\ Casos\ de\ Uso)|
|-------------------|-------------------|-------------------------------|

