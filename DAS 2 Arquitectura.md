|[1 Introducción](DAS\ 1\ Introduccion)|[Índice](DAS\ Index)|[3 Objetivos y Limitaciones de la Arquitectura](DAS\ 3\ Objetivos\ y\ Limitaciones\ de\ la\ Arquitectura)|
|-------------------|---------------------|-----------------------------|
------------------------------------------------------------------------

# 2 Arquitectura

El sistema FONDA consta de dos aplicaciones que pretenden automatizar la gestión de restaurantes (BackOffice) y el control de servicios a comensales (FrontOffice). Cada una de estas aplicaciones estará desarrollada bajo el paradigma de Programación Orientada a Objetos.

El sistema como un conjunto de aplicaciones se presenta bajo una arquitectura de N capas, una capa por encima de otra en donde la capa superior utiliza los servicios definidos por la capa inferior siendo esta inherente de la existencia de la superior, permitiendo la clara separación de responsabilidades y la reutilización. En la siguiente imagen se presenta una vista general de la organización de las capas en el sistema.

![Capas de desarrollo del sistema Fonda](images/DAS_2_Capas.png)

*Descripción de capas*

**Persistencia de datos:** Es la capa más baja de la arquitectura, su objetivo es la persistencia de los datos que serán usados en el sistema a través del tiempo. Está compuesta por un sistema gestor de bases de datos (SGBD) como almacén principal de datos, y archivos que contendrán información de ciertas entidades específicamente usados en FrontOffice como cache.

**Acceso a datos:** Es la capa directamente por encima de la capa de persistencia de datos y es la encargada de la implementación de los procedimientos que permitirán a las capas superiores la obtención y guardado de los datos.

**Lógica de negocio:** Es la capa directamente por encima de la capa de acceso a datos y es la encargada de la implementación de procedimientos de administración y control de los datos en concordancia con las necesidades y funcionalidades indicadas en el documento de especificación de requerimientos del software. 
 
**Presentación:** Esta capa es la encargada de implementar las interfaces de interacción entre los usuarios y el sistema, representa la capa más alta y usa las interfaces estándares que pone a disposición la capa de lógica de negocio.

**Servicios:** Esta capa es la encargada de implementar las interfaces de interacción del sistema con otros sistemas o aplicaciones. Está compuesto principalmente por la implementación de un servicio web.

**Dominio:** Capa que es usada horizontalmente por las demás capas, y está representada por entidades y objetos que forman parte conceptual del dominio del negocio.

**Manejo de errores:** Capa que es usada horizontalmente por las demás capas, y está representada por objetos que permiten el control de errores y comportamientos no deseados en el sistema danto robustez al sistema. Están compuestas por objetos de control, creación de excepciones.

En el siguiente gráfico se muestra en detalle de la interacción de las capas horizontales separadas por las aplicaciones que componen a FONDA.

![Capas de desarrollo del sistema Fonda](images/DAS_2_Capas_2.png)

Se puede observan 3 componentes principales *BackOffice* que representa la aplicación web para la administración y control interna de los restaurantes, *BackEnd* que representa los servicios web que se publican para el uso por parte del *FrontOffice* aplicación móvil bajo el entorno de android que es usada por los clientes de los restaurantes.

Dentro de los aspectos más relevantes dentro de interacción de las capas destaca el reuso de las capas de acceso a datos y persistencia de datos en las aplicaciones *BackOffice* y *BackEnd* y la integración del *FrontOffice* a través de la comunicación de la capa de servicios y acceso a datos.

------------------------------------------------------------------------
|[1 Introducción](DAS\ 1\ Introduccion)|[Índice](DAS\ Index)|[3 Objetivos y Limitaciones de la Arquitectura](DAS\ 3\ Objetivos\ y\ Limitaciones\ de\ la\ Arquitectura)|
|-------------------|---------------------|-----------------------------|