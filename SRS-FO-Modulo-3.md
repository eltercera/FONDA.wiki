|[3.1.6 FrontOffice - Módulo 2](SRS-FO-Modulo-2)|[Índice](SRS-Index)|[3.1.8 FrontOffice - Módulo 4](SRS-FO-Modulo-4)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
---------------------------------------------------------------------------------------------------------------------

### 3.1.7 FrontOffice - Módulo 3: Módulo para la búsqueda de restaurantes

#### 3.1.7.1 Propósito

El desarrollo de este módulo tiene como finalidad de prestar al usuario una herramienta para la búsqueda de restaurantes y su información relevante con la ayuda de filtros.

#### 3.1.7.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_3_1 | El sistema deberá permitir realizar búsquedas de restaurantes según: su tipo, zona o una palabra clave. | Alta |
| FONDA_RF_FO_3_2 | El sistema deberá permitir la consulta de información pertinente de cada restaurante. | Alta |
| FONDA_RF_FO_3_3 | El sistema deberá listar los restaurantes ordenados alfabéticamente.  | Media |

#### 3.1.7.3 Casos de uso

| Identificador | FONDA_CU_FO_3_1 |
|-------------:|:------------|
| **Caso de uso** | Buscar restaurantes |
| **Precondición** | Usuario resgritrado e iniciada una sesión. |
| **Condición final de éxito** | Lista de restaurantes mostrada en pantalla. |
| **Condición Final de Fallo** | Mensaje de error monstrado en pantalla. |
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario presiona la opción de Restaurantes en el menú principal. |

##### Escenario Principal de Éxito 
* 1. La aplicación solicita al servicio web una lista de restaurantes.
* 2. El servicio web consulta, genera y responde con una lista de restaurantes.
* 3. La aplicación muestra en pantalla la lista de restaurantes.

##### Extensiones
* 1.1 La aplicación no logra establecer conexión con el servicio web.
 * 1.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 2.1 El servicio web no consigue menos de 1 restaurante.
 * 2.1.1 El servicio web retorna una lista vacía.
 * 2.1.2 La aplicación muestra un mensaje de notificación al usuario.
* 2.2 El servicio web genera un error.
 * 2.2.1 El servicio web retorna una la informacion del error.
 * 2.2.2 La aplicación muestra un mensaje de notificación al usuario.

***
| Identificador | FONDA_CU_FO_3_2 |
|-------------:|:------------|
| **Caso de uso** | Aplicar filtros a busqueda |
| **Precondición** | Usuario resgritrado e iniciada una sesión. |
| **Condición final de éxito** | Lista de restaurantes filtrada mostrada en pantalla. |
| **Condición Final de Fallo** | Mensaje de error monstrado en pantalla. |
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario presiona la opción de Restaurantes en el menú principal y seleccione una pestaña de filtro. |

##### Escenario Principal de Éxito 
* 1. La aplicación solicita al servicio web una lista de restaurantes con la aplicación de un filtro.
* 2. El servicio web consulta, genera y responde con una lista de restaurantes aplicado el filtro.
* 3. La aplicación muestra en pantalla la lista de restaurantes aplicado el filtro.

##### Extensiones
* 1.1 La aplicación no logra establecer conexión con el servicio web.
 * 1.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 2.1 El servicio web no consigue menos de 1 restaurante aplicado el filtro.
 * 2.1.1 El servicio web retorna una lista vacía.
 * 2.1.2 La aplicación muestra un mensaje de notificación al usuario.
* 2.2 El servicio web genera un error.
 * 2.2.1 El servicio web retorna una la informacion del error.
 * 2.2.2 La aplicación muestra un mensaje de notificación al usuario.

***
| Identificador | FONDA_CU_FO_3_3 |
|-------------:|:------------|
| **Caso de uso** | Consultar restaurante. |
| **Precondición** | Usuario resgritrado, iniciada una sesión, y Buscar restaurantes realizada |
| **Condición final de éxito** | Información relevante de un restaurante mostrada en pantalla. |
| **Condición Final de Fallo** | Mensaje de error monstrado en pantalla. |
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario selecciona un restaurante de la lista. |

##### Escenario Principal de Éxito 
* 1. La aplicación solicita al servicio web la  información de un restaurante.
* 2. El servicio web responde con la información del restaurante solicitado.
* 3. La aplicación muestra la información del restaurante en pantalla.

##### Extensiones
* 1.1 La aplicación no logra establecer conexión con el servicio web.
 * 1.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 2.2 El servicio web genera un error.
 * 2.2.1 El servicio web retorna una la informacion del error.
 * 2.2.2 La aplicación muestra un mensaje de notificación al usuario.

---------------------------------------------------------------------------------------------------------------------
|[3.1.6 FrontOffice - Módulo 2](SRS-FO-Modulo-2)|[Índice](SRS-Index)|[3.1.8 FrontOffice - Módulo 4](SRS-FO-Modulo-4)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
