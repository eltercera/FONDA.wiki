|[3.1.5 FrontOffice - Módulo 1](SRS-FO-Modulo-1)|[Índice](SRS-Index)|[3.1.7 FrontOffice - Módulo 3](SRS-FO-Modulo-3)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
---------------------------------------------------------------------------------------------------------------------

### 3.1.6 FrontOffice - Módulo 2: Módulo para el registro de restaurantes favoritos

#### 3.1.6.1 Propósito

Este módulo proveerá al usuario los medios para agregar y quitar restaurantes a su lista de restaurantes favoritos. El usuario también podrá consultar toda la información referente a los restaurantes que están en su lista de restaurantes favoritos.

#### 3.1.6.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_2_1 | El sistema deberá darle al usuario la posibilidad de agregar restaurantes a su lista de restaurantes favoritos a partir de una lista con todos los nombres de los restaurantes que están en el sistema o un mapa con la ubicación geográfica de los restaurantes que están en el sistema.| Alta |
| FONDA_RF_FO_2_2 | El sistema deberá generar una lista en donde se muestre el nombre de los restaurantes favoritos del cliente, pudiendo acceder a la información general de un restaurante en especifico..| Alta |
| FONDA_RF_FO_2_3 | El sistema deberá darle al usuario la posibilidad de eliminar restaurantes de su lista de restaurantes favoritos. | Baja |

#### 3.1.6.3 Casos de uso

| Identificador | FONDA_CU_FO_2_1 |
|-------------:|:------------|
| Caso de uso | Agregar restaurante a la lista de restaurantes favoritos |
| **Precondición** | Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet. |
| **Condición final de éxito** | El cliente podrá agregar un restaurante a su lista de restaurantes favoritos  |
| **Condición Final de Fallo** | El cliente no logro agregar un restaurante a su lista de restaurantes favoritos |
| **Actor(es) Primario(s)** | Cliente |
| Disparador | Seleccionar en la aplicación móvil la opción de "restaurantes favoritos" seguido de la sub opción "agregar restaurante (botón con signo +)" y posteriormente la elección del restaurante a agregar |

##### Escenario Principal de Éxito 
* 1. Una vez logueado, el cliente selecciona en el menú "Restaurantes Favoritos"
* 2. El cliente selecciona la opción de "Agregar restaurante", esta opción se identifica con un botón en el lado superior derecho con el signo +.
* 3. El cliente selecciona un restaurante de la lista de todos los restaurantes en el sistema.
* 4  El cliente confirma la agregación del restaurante.
* 5. El sistema agrega el restaurante a la lista de restaurantes favoritos vinculada al usuario.
* 6. La aplicacion muestra un mensaje por pantalla, indicando que el restaurante fue agregado exitosamente.

##### Extensiones
* 2.1 Error de conexion.
 * 2.1.1 La aplicacion pierde la informacion a cargar y debe regresar al paso 1	una vez que recobre la conexion.
 


***
| Identificador | FONDA_CU_FO_2_2 |
|-------------:|:------------|
| Caso de uso | Eliminar restaurante de la lista de restaurantes favoritos |
| **Precondición** |  Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet.|
| **Condición final de éxito** | El cliente podrá eliminar restaurante de su lista de restaurante favoritos |
| **Condición Final de Fallo** | El cliente no logro eliminar un restaurante de su lista de restaurantes favoritos |
| **Actor(es) Primario(s)** | Cliente|
| Disparador | Seleccionar en la aplicación móvil la opción de "restaurantes favoritos" seguido de la sub opción "Eliminar restaurante" en conjunto con la elección del restaurante a eliminar|

##### Escenario Principal de Éxito 
* 1. Una vez logueado, el cliente selecciona en el menu "Restaurantes Favoritos".
* 2. El cliente selecciona la opción de "Eliminar restaurante" en conjunto con el restaurante a eliminar,esta opción se identifica con un botón en el lado derecho del restaurante a elegir con un signo -.
* 3. El cliente confirma la eliminación del restaurante.
* 4. El sistema elimina el restaurante de la lista de restaurantes favoritos vinculada al usuario.
* 5. La aplicacion muestra un mensaje por pantalla, indicando que el restaurante fue eliminado exitosamente.

##### Extensiones
* 2.1 Error de conexion.
 * 2.1.1 La aplicacion pierde la informacion a cargar y debe regresar al paso 1	una vez que recobre la conexion.

***
| Identificador | FONDA_CU_FO_2_3 |
|-------------:|:------------|
| Caso de uso | Consultar lista de restaurantes favoritos |
| **Precondición** | Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet.|
| **Condición final de éxito** | El cliente podrá consultar los restaurante de su lista de restaurante favoritos|
| **Condición Final de Fallo** | El cliente no podrá consultar un restaurante de su lista de restaurantes favoritos | 
| **Actor(es) Primario(s)** | Cliente|
| Disparador | Seleccionar en la aplicacion movil la opcion de "restaurantes favoritos".|

##### Escenario Principal de Éxito 
* 1. Una vez logueado, el cliente selecciona en el menu "Restaurantes Favoritos".

##### Extensiones
* 2.1 Error de conexion.
 * 2.1.1 La aplicacion pierde la informacion a cargar y debe regresar al paso 1	una vez que recobre la conexion.

---------------------------------------------------------------------------------------------------------------------
|[3.1.5 FrontOffice - Módulo 1](SRS-FO-Modulo-1)|[Índice](SRS-Index)|[3.1.7 FrontOffice - Módulo 3](SRS-FO-Modulo-3)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
