|[4 Vistas de Casos de Uso](DAS\ 4\ Vistas\ de\ Casos\ de\ Uso)|[Índice](DAS\ Index)|[6 Esquema de Procesos](DAS\ 6\ Esquema\ de\ Procesos)|
|-------------------|-------------------------|-------------------------|
------------------------------------------------------------------------

# 5 Esquema Lógico

## 5.1 Descomposición del Modelo de Diseño

El siguiente diagrama de clase se representa las entidades que conforman el dominio del sistema.

[![Diagrama de Dominio de Clases](images/Dominio_de_Clases.png)](images/Dominio_de_Clases.png)

Estructuras significativas del diseño:

* **Commensal:** Representa la sesión del comensal en el sistema por la cual realizara las reservaciones y ordenes, tiene asociada la cuenta de usuario para el ingreso al sistema y los perfiles que pertenecen a esta.
* **Employee:** Representa al empleado del restaurante, engloba los datos genéricos de una persona y el rol que desempeña en el restaurante.
* **Invoice**: Es el registro de facturación realizado por la caja del restaurante hacia un comensal. Contiene los pedidos que realizo una mesa, el comensal responsable de efectuar el pago y medio de pago que se aplico.
* **Reservation:** Representa la reservación de un comensal en un restaurante, contiene los datos de la fecha en que se hizo la reserva, la fecha de reservación, la cantidad de puestos, la mesa y el restaurante en que se hizo la reservación.
* **Restaurant:** Contiene la información pertinente del restaurante como el nombre, hora de cierre, ranking, coordenas, empleados, mesas, menúes, entre otros.
* **Profile:** Simboliza un perfil asociado a la cuenta de usuario con el cual se realizan las ordenes en el restaurante.
* **DishOrder:** Registro de un platillo asociado a la cuenta de pedidos de un perfil, contiene el plato solicitado y su cantidad.
* **Dish**: Representa el plato del menú con su respectiva información de descripción, costo e imagen.
* **MenuCategory:** Conforma el menú de un restaurante englobando los platillos de un restaurante según una categoría 
* **Table:** Representa el numero de la mesa de un restaurante con su capacidad.

En el siguiente diagrama se presenta las relaciones de herencia que se presentan en las clases del dominio del sistema.

![Diagrama de Dominio de Clases](images/Clases_Herencias.png)

En el siguiente diagrama se presenta la composición de las clases que par control de los estados de las entidades que conforman el dominio del sistema

![Diagrama de Dominio de Clases](images/Clase_Status.png)

## 5.2 Diseño de Paquetes

**Diagrama de paquetes (BackOffice/BackEnd)**
[![Diagrama de paquetes (BackOffice/BackEnd)](images/Paquetes-BackOffice.png)](images/Paquetes-BackOffice.png)

**Diagrama de paquetes (FrontOffice)**
[![Diagrama de paquetes (FrontOffice)](images/Paquetes-FrontOffice.png)](images/Paquetes-FrontOffice.png)

## 5.3 Diseño de capas y patrones

**Diagrama de clases capa de acceso a datos (BackOffice/BackEnd)**

[![Diagrama de clases capa de acceso a datos (BackOffice/BackEnd)](images//DAS-DataAccessBackOfficeBackend.png)](images/DAS-DataAccessBackOfficeBackend.png)

El diseño de la capa de acceso a datos mostrada de forma general en el diagrama anterior está basada en el patrón de diseño de Data Access Object (DAO), agregando una fuerte definición de interfaces para el acceso a las entidades del dominio. Se destaca el uso de Fluent NHibernate como herramienta de Object-Relational mapping (ORM) dentro del paquete “com.ds201625.fondaDataAccess.HibenateDAO” en el cual se implementan todas las interfaces definidas por los demás paquetes dentro de esta capa realizando una clara separación de responsabilidades y de ser necesario el reemplazo de este paquete sin necesidad ser afectadas las capas superiores.

**Diagrama de clases capa de lógica de negocio (BackOffice)**

[Diagrama de clases capa de lógica de negocio (BackOffice)]

**Diagrama de clases capa de presentación (BackOffice)**

[Diagrama de clases capa de presentación (BackOffice)]

**Diagrama de clases capa de lógica de negocio (BackEnd)**

[![Diagrama de clases capa de lógica de negocio (BackEnd)](images/DAS-Logicabackend.png)](images/DAS-Logicabackend.png)

El diseño de la capa de lógica de negocio para el BackEnd o servicios web de cara a los clientes, se realizó en base al patrón de diseño Comando. En el diagrama anterior se muestra en general el diseño de clases para esta capa, la cual consta de una interfaz única donde se definen los métodos genéricos para el paso de parametros, ejecución y obtención de resultados que deben implementar los comandos. A través de la fábrica de comando *BackEndFactoryCommand* las capas superiores pueden obtener los distintos comandos implementados a través de la única interfaz *ICommand* permitiendo un alto encapsulamiento de la capa de lógica de negocio.

**Diagrama de clases capa de acceso a datos (FrontOffice)**

[![Diagrama de clases capa de acceso a datos (FrontOffice)](images/DAS-DataAccessFrontOffice.png)](images/DAS-DataAccessFrontOffice.png)

El diseño de la capa de acceso a datos para el FrontOffice o la aplicación móvil en Android es similar al diseño aplicado en la capa de acceso a datos (BackOffice/BackEnd) en base a que la mayoría de los datos serán obtenidos a través de un servicio web se usó como sufijo o prefijo de las clases el nombre *service*. Se destaca el uso de la librería Retrofit que provee una rápida implementación de clientes http para el consumo de servicios web de tipo RestFull.

**Diagrama de clases capa de lógica de negocio (FrontOffice)**

[![Diagrama de clases capa de acceso a datos (FrontOffice)](images/DAS-LogicaFrontOffice.png)](images/DAS-LogicaFrontOffice.png)

El diseño de la capa de lógica de negocio para FrontOffice o la aplicación móvil en Android es el mismo diseño utilizado en la capa de lógica de negocio (BackEnd), solo se modifican los nombres de acuerdo a los estándares de codificación del lenguaje de programación.

**Diagrama de clases capa de presentación (BackOffice)**

[[!Diagrama de clases capa de presentación (BackOffice)](images/BO_Logica_Negocio.png)]](images/BO_Logica_Negocio.png)

------------------------------------------------------------------------
|[4 Vistas de Casos de Uso](DAS\ 4\ Vistas\ de\ Casos\ de\ Uso)|[Índice](DAS\ Index)|[6 Esquema de Procesos](DAS\ 6\ Esquema\ de\ Procesos)|
|-------------------|------------------------|--------------------------|