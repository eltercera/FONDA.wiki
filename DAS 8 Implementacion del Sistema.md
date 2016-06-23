|[6 Esquema de Procesos](DAS\ 6\ Esquema\ de\ Procesos)|[Índice](DAS\ Index)|[8 Almacenamiento de Datos](DAS\ 9\ Almacenamiento\ de\ Datos)|
|-------------------|------------------------|--------------------------|
------------------------------------------------------------------------

# 7 Implementación del Sistema

**Diagrama de despliegue**

[![Diagrama de paquetes (FrontOffice)](images/DAS-Despliegue.png)](images/DAS-Despliegue.png)

En el diagrama anterior se muestra el en general el despliegue de los proyectos dentro de los nodos.

* **Mobile Device:** Representa a un dispositivo móvil con sistema operativo Andriod en donde se instala la aplicación APP.apk que es generada a partir del proyecto FrontOffice.

* **Microsoft ISS:** o *Internet Information Services* es el servidor web que contendrá:
** El site para el despliegue del BackOffice sobre un protocolo HTTP estándar que será accesible a través de un explorador web.
** El site para el despliegue del BackEnd o servicio web sobre un protocolo HTTP estándar sobre el puerto 8080.
* **Microsoft SQL Server:** Servidor de que contiene el del Sistema administrador de bases de datos a la cual accederán el BackOffice y BackEnd y contendrá la base de datos para la persistencia de datos.

------------------------------------------------------------------------
|[6 Esquema de Procesos](DAS\ 6\ Esquema\ de\ Procesos)|[Índice](DAS\ Index)|[8 Almacenamiento de Datos](DAS\ 9\ Almacenamiento\ de\ Datos)|
|-------------------|-------------------------|-------------------------|