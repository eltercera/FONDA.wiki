|[1 Introducción](SRS-1-Introduccion)|[Índice](SRS-Index)|[3 Especificación de requerimientos](SRS-3-Especificacion-de-requerimientos)|
|------------------------------------|-------------------|----------------------------------------------------------------------------|
---------------------------------------------------------------------------------------------------------------------------------------

# 2 Descripción general


## 2.1 Perspectiva del producto

## 2.2 Funciones del producto

**BackOffice:** será un sistema en donde se podrá administrar los aspectos básicos de un restaurante, los cuales son:

* Gestión de usuarios, autenticación y seguridad.
* Gestión de los restaurantes, comensales, mesas y geoposición.
* Gestión de menú, recomendaciones del día y precios.
* Gestión de caja del restaurante.

**FronOffice:** será una aplicación móvil que permitirá a los comensales realizar lo siguiente:

* Registrarse como usuario.
* Gestionar sus restaurantes favoritos.
* La búsqueda de restaurantes.
* Realizar la reserva de mesas y el arrivo al restaurante.
* Realizar y pagar sus ordenes, no se podrá realizar el pago concretamente con tarjeta de débito ni de crédito.


## 2.3 Características de los usuarios

Fonda es un sistema que pretende automatizar toda la gestión de restaurantes enfocado en tres tipos de usuarios, los cuales son:
 * Los administradores de los restaurantes, los cuales llevan todo lo referente a la administracion de los mismos como el menú, la disponibilidad de mesas, entre otros.
 * Los Cajeros, los cuales se encargan del cobro y cierre de las mesas.
 * Los comensales o clientes que son todos aquellos que asisten a los restaurantes y buscan información sobre los mismos.

## 2.4 Restricciones

El Sistema FONDA debe funcionar en un entorno web y móvil específicamente Android.

## 2.5 Suposiciones y dependencias

Para que este sistema pueda poseer la propiedad de Correcto, se debe tener un servidor con el sistema operativo Windows Server que esté más actualizado al momento de utilizarlo, con el manejador de base de datos SQL Server 2014. Para complementar esta característica del Software se asume que los usuarios deben tener activado el JavaScript en cada uno de sus navegadores, ya que si no lo tienen el sistema no podrá ser Correcto. 

---------------------------------------------------------------------------------------------------------------------------------------
|[1 Introducción](SRS-1-Introduccion)|[Índice](SRS-Index)|[3 Especificación de requerimientos](SRS-3-Especificacion-de-requerimientos)|
|------------------------------------|-------------------|----------------------------------------------------------------------------|