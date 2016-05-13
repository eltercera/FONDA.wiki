|[3.1.5 FrontOffice - Módulo 1](SRS-FO-Modulo-1)|[Índice](SRS-Index)|[3.1.7 FrontOffice - Módulo 3](SRS-FO-Modulo-3)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
---------------------------------------------------------------------------------------------------------------------

### 3.1.6 FrontOffice - Módulo 2: Módulo para el registro de restaurantes favoritos

#### 3.1.6.1 Propósito

Este módulo proveerá al usuario los medios para agregar y quitar restaurantes a su lista de restaurantes favoritos. El usuario también podrá consultar toda la información referente a los restaurantes que están en su lista de restaurantes favoritos.

#### 3.1.6.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_2_1 | El sistema deberá darle al usuario la posibilidad de agregar restaurantes a su lista de restaurantes favoritos a partir de un filtrado de restaurantes que desee seleccionar el usuario | Alta |
| FONDA_RF_FO_2_2 | El sistema deberá generar una lista en donde se muestre el nombre de los restaurantes favoritos del usuario, pudiendo acceder a la información general de los restaurantes.| Alta |
| FONDA_RF_FO_2_3 | El sistema deberá darle al usuario la posibilidad de eliminar restaurantes de su lista de restaurantes favoritos. | Baja |

#### 3.1.6.3 Casos de uso

| Identificador | FONDA_CU_FO_2_1 |
|-------------:|:------------|
| Caso de uso | Agregar restaurante a la lista de restaurantes favoritos |
| **Precondición** | Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet. |
| **Condición final de éxito** | El cliente podrá agregar un restaurante a su lista de restaurantes favoritos  |
| **Condición Final de Fallo** | El cliente no logro agregar un restaurante a su lista de restaurantes favoritos |
| **Actor(es) Primario(s)** | Cliente |
| Disparador | Seleccionar en la aplicación móvil la opción de buscar restaurantes, seguido de esto, el usuario seleccionara alguno de los filtros para buscar restaurantes, realizara la búsqueda. El usuario podrá acceder a la información general de los restaurantes que encontró la búsqueda y por ultimo dará click en la estrella de favoritos para agregar este restaurante a la lista de favoritos|

##### Escenario Principal de Éxito 
* 1. Una vez logueado, el cliente realiza una busqueda filtrada de restaurantes,consulta la información general del restaurante a agregar.
* 2  El cliente da click en estrella de restaurantes favoritos.
* 3. El sistema agrega el restaurante a la lista de restaurantes favoritos vinculada al usuario.
* 4. La aplicación muestra un mensaje por pantalla, indicando que el restaurante fue agregado exitosamente.

##### Extensiones
* 2.1 Error de conexión.
 * 2.1.1 La aplicación pierde la información a cargar y debe regresar al paso 1	una vez que recobre la conexión.
 


***
| Identificador | FONDA_CU_FO_2_2 |
|-------------:|:------------|
| Caso de uso | Eliminar restaurante de la lista de restaurantes favoritos |
| **Precondición** |  Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet.|
| **Condición final de éxito** | El cliente podrá eliminar un restaurante de su lista de restaurante favoritos |
| **Condición Final de Fallo** | El cliente no logro eliminar un restaurante de su lista de restaurantes favoritos |
| **Actor(es) Primario(s)** | Cliente|
| Disparador | Seleccionar en la aplicación móvil la opción de "favoritos" dando click en el menú desplegable en la parte superior izquierda, luego de esto consultar la información general del restaurant a eliminar de la lista de restaurant dando click en el mismo.Seguido de esto dar click en la estrella de favoritos|

##### Escenario Principal de Éxito 
* 1. Una vez logueado, el cliente selecciona el menu de "Favoritos",consulta la información general del restaurante a agregar.
* 2  El cliente da click en estrella de restaurantes favoritos.
* 3. El sistema elimina el restaurante a la lista de restaurantes favoritos vinculada al usuario.
* 4. La aplicación muestra un mensaje por pantalla, indicando que el restaurante fue agregado exitosamente.

##### Extensiones
* 2.1 Error de conexión.
 * 2.1.1 La aplicación pierde la información a cargar y debe regresar al paso 1	una vez que recobre la conexión.
 * 2.2 El usuario no tiene restaurantes favoritos.
 * 2.1.1 La aplicación muestra un mensaje por pantalla, indicando que el usuario no tiene restaurantes favoritos.

***
| Identificador | FONDA_CU_FO_2_3 |
|-------------:|:------------|
| Caso de uso | Consultar lista de restaurantes favoritos |
| **Precondición** | Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet.|
| **Condición final de éxito** | El cliente podrá consultar los restaurante de su lista de restaurante favoritos|
| **Condición Final de Fallo** | El cliente no podrá consultar un restaurante de su lista de restaurantes favoritos | 
| **Actor(es) Primario(s)** | Cliente|
| Disparador | Seleccionar en la aplicacion movil la opcion de "favoritos".|

##### Escenario Principal de Éxito 
* 1. Una vez logueado, el cliente selecciona en el menu "Favoritos".

##### Extensiones
* 2.1 Error de conexion.
 * 2.1.1 La aplicacion pierde la informacion a cargar y debe regresar al paso 1	una vez que recobre la conexion.
 * 2.2 El usuario no tiene restaurantes favoritos.
 * 2.1.1 La aplicación muestra un mensaje por pantalla, indicando que el usuario no tiene restaurantes favoritos.

---------------------------------------------------------------------------------------------------------------------
|[3.1.5 FrontOffice - Módulo 1](SRS-FO-Modulo-1)|[Índice](SRS-Index)|[3.1.7 FrontOffice - Módulo 3](SRS-FO-Modulo-3)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
