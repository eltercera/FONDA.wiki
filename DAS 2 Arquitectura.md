|[1 Introducción](DAS\ 1\ Introduccion)|[Índice](DAS\ Index)|[3 Objetivos y Limitaciones de la Arquitectura](DAS\ 3\ Objetivos\ y\ Limitaciones\ de\ la\ Arquitectura)|
|-------------------|---------------------|-----------------------------|
------------------------------------------------------------------------

# 2 Arquitectura


[ Esta sección describe la arquitectura de software del sistema actual, la forma en que se representa, los casos de uso, el modelo lógico, los procesos , configuracion e implementación, enumera los puntos de vista que son necesarios , y para cada seccion, explica qué tipos de elementos de modelo que contiene.]

El sistema FONDA consta de dos aplicaciones que pretenden automatizar la gestión de restaurantes (BackOffice) y el control de servicios a comensales (FrontOffice). Cada una de estas aplicaciones estará desarrollada bajo un entorno Web bajo el paradigma OO y se comunicaran por medio de un servidor Web que estará implementado en el BackOffice.

Al presentar una arquitectura cliente-servidor, entre el FrontOffice y el BackOffice, por tanto, para separar la lógica del sistema de su presentación y poseer una abstracción en las diferentes áreas de desarrollo, se realizara una programación por capas o multinivel como se muestra en la figura "Arquitectura - Capas de desarrollo del sistema Fonda".

![Capas de desarrollo del sistema Fonda](images/DAS_2_Capas.png)

* Capa de Presentación: Contiene el diseño de las interfaces que serán mostradas a los usuarios para comunicar y captar la información o su interacción con el sistema.
* Capa Lógica: Esta compuesta por los procesos o funcionalidades del sistema a ser ejecutados por sus llamadas en la capa de presentación que conllevan a solicitar los datos en la capa de Acceso a datos para ser procesados y otorgar una respuesta al usuario. Es decir, comunica por medio de procesos a la capa de presentación con la capa de Acceso a datos. 
* Capa de Acceso a Datos: Se encarga de la interacción con el gestor de base de datos del sistema para el almacenamiento y control de la data.
* Domain: Es una capa vertical que afecta en el diseño e implementación de las tres capas, mencionadas anteriormente, debido a que en esta se establece el dominio de sistema: Entidades u Objetos, Requerimientos, Layers, entre otros.

Como se muestra en la figura anterior, el sistema FONDA ofrecera al usuario un servicio WEB al cual podra acceder por medio del portal web (BackOffice) y/o el aplicativo movil (FrontOffice) para realizar sus solicitudes. A continuacion se definen las vistas y secciones de la arquitectura que se detallan en el presente documento para documentar como esta conformado el sistema:

*	Vistas de Casos de USO: Se describen los casos de usos de las funcionalidades del sistema y su influencia en el diseño de la arquitectura.
*	Esquema Lógico: Describe el modelo de objetos de diseño, la implementación de los casos de uso y requisitos del sistema.
*	Esquema de Procesos: Define el proceso de ejecución de cada caso de uso, su concurrencia y sincronización en los aspectos de diseño.
*	Configuración del entorno: Describe el ambiente del sistema FONDA, indicando las herramientas que fueron utilizadas para su desarrollo.
*	Implementación del sistema: En esta sección se describe la estructura general del modelo de implementación, la descomposición del software en capas y subsistemas en el modelo de implementación.
*	Almacenamiento de Datos: Establece la estructura y acceso del sistema de almacenamiento de datos.






------------------------------------------------------------------------
|[1 Introducción](DAS\ 1\ Introduccion)|[Índice](DAS\ Index)|[3 Objetivos y Limitaciones de la Arquitectura](DAS\ 3\ Objetivos\ y\ Limitaciones\ de\ la\ Arquitectura)|
|-------------------|---------------------|-----------------------------|