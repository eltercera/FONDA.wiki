|[3.1.6 FrontOffice - Módulo 2](SRS-FO-Modulo-2)|[Índice](SRS-Index)|[3.1.8 FrontOffice - Módulo 4](SRS-FO-Modulo-4)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
---------------------------------------------------------------------------------------------------------------------

### 3.1.7 FrontOffice - Módulo 3: Módulo para la búsqueda de restaurantes

#### 3.1.7.1 Propósito
El desarrollo de este módulo tiene como finalidad encontrar los restaurantes según las preferencias de cada cliente las cuales están basadas en los diferentes filtros que el cliente seleccione. Asimismo el módulo es capaz de sugerir al cliente una serie de restaurantes. soy gabriela una idiota

#### 3.1.7.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_3_1 | El sistema deberá permitir realizar búsquedas de restaurantes según una serie de filtros: Tipo de comida, zona, costo, horario (desayuno, almuerzo, cena), cercanos a mí. El cliente deberá elegir mínimo un filtro. | Alta |
| FONDA_RF_FO_3_2 | El sistema deberá permitir realizar la búsqueda de restaurantes mediante un campo de texto, ingresando por lo menos una palabra clave. | Alta |
| FONDA_RF_FO_3_3 | El sistema deberá consultar la información pertinente de cada restaurante según el cliente seleccione.  | Media |
| FONDA_RF_FO_3_4 | El sistema deberá listar los restaurantes de forma ordenada según los filtros que el cliente indique. | Media |
| FONDA_RF_FO_3_5 | El sistema deberá mostrar al cliente una lista de sugerencias de los restaurantes más atractivos. | Alta |
#### 3.1.7.3 Casos de uso

| Identificador | FONDA_CU_FO_3_1 |
|-------------:|:------------|
| Caso de uso | Buscar restaurantes |
| **Precondición** | El usuario debe previamente registrarse o iniciar sesión en el sistema. |
| **Condición final de éxito** | Se mostrará en pantalla la solicitud de búsqueda según los parámetros o palabra clave que ha establecido anteriormente el usuario. |
| **Condición Final de Fallo** | Se le indicará al usuario que el resultado de su búsqueda no pudo ser completado debido a que el filtrado no encontró ninguna opción o no introdujo una palabra clave exacta. |
| **Actor(es) Primario(s)** | Cliente |
| Disparador | El usuario selecciona la opción de búsqueda. |

##### Escenario Principal de Éxito 
* 1. El usuario ingresa a la sección de búsqueda de restaurantes.
* 2. El usuario selecciona por lo menos un filtro o escribe en el campo de búsqueda mínimo una palabra clave para la consulta y selecciona el botón de buscar.
* 3. Se muestran en pantalla los restaurantes que coincidan con los filtros de búsqueda.

##### Extensiones
* 2.1 Colocar una palabra clave que no coincida con la información de algún restaurante.
 * 2.1.1 Regresar a la pantalla de búsqueda.
 * 2.1.2 Colocar una nueva palabra clave.
* 2.2 Colocar una serie de filtros que no tengan coincidencia con la información de algún restaurante.
 * 2.2.1 Regresar a la pantalla de búsqueda.
 * 2.2.2 Colocar una serie de filtros. Por lo menos uno.

***
| Identificador | FONDA_CU_FO_3_2 |
|-------------:|:------------|
| Caso de uso | Consultar sugerencias |
| **Precondición** | El usuario debe seleccionar la opción de consultar sugerencias |
| **Condición final de éxito** | Se mostrará al cliente la recomendación de un restaurante. |
| **Condición Final de Fallo** | No se muestra al usuario la información consultada. |
| **Actor(es) Primario(s)** | Cliente |
| Disparador | El usuario selecciona la opción “Consultar sugerencias” |

##### Escenario Principal de Éxito 
* 1. El cliente selecciona la opción de Consultar sugerencias.
* 2. Se muestra en pantalla un restaurante elegido por el sistema para la recomendación ante el cliente.

##### Extensiones
* 2.1 Error de conexión
 * 2.1.1 La aplicación pierde la información en el momento de carga.
 * 2.1.2 Regresar a la pantalla principal para consultar nuevamente.

***
| Identificador | FONDA_CU_FO_3_3 |
|-------------:|:------------|
| Caso de uso | Consultar restaurante. |
| **Precondición** | El usuario previamente tuvo que realizar una búsqueda. |
| **Condición final de éxito** | Se mostrará la información detallada del restaurante seleccionado por cliente. |
| **Condición Final de Fallo** | No se muestra al usuario la información consultada. |
| **Actor(es) Primario(s)** | Cliente |
| Disparador | El usuario selecciona un restaurante |

##### Escenario Principal de Éxito 
* 1. El cliente selecciona un restaurante de la lista
* 2. Se muestra en pantalla los datos detallados del restaurante elegido.

##### Extensiones
* 2.1 Error de conexión
 * 2.1.1 La aplicación pierde la información en el momento de carga.
 * 2.1.2 Regresar a la lista de búsqueda de restaurantes.
 * 2.1.3 Seleccionar nuevamente un restaurante.

***
| Identificador | FONDA_CU_FO_3_4 |
|-------------:|:------------|
| Caso de uso | Seleccionar filtro. |
| **Precondición** | El usuario tuvo que seleccionar la opción Buscar Restaurante. |
| **Condición final de éxito** | Se seleccionan los respectivos filtros para la búsqueda. |
| **Condición Final de Fallo** | No se pueden seleccionar los filtros que se necesitan. |
| **Actor(es) Primario(s)** | Cliente |
| Disparador | Seleccionar la opción Buscar Restaurante |

##### Escenario Principal de Éxito 
* 1. El cliente selecciona los filtros que quiere para consultar la lista de restaurantes.

##### Extensiones
* 2.1 Error de conexión
 * 2.1.1 La aplicación pierde la información en el momento de carga.
 * 2.1.2 Regresar y presionar de nuevo Buscar Restaurante.

***
| Identificador | FONDA_CU_FO_3_5 |
|-------------:|:------------|
| Caso de uso | Seleccionar palabra clave como filtro. |
| **Precondición** | El usuario tuvo que seleccionar la opción Buscar Restaurante. |
| **Condición final de éxito** | Se escribe una palabra clave que trabaje como filtro para la búsqueda de restaurantes. |
| **Condición Final de Fallo** | No se puede escribir la palabra clave que se desea. |
| **Actor(es) Primario(s)** | Cliente |
| Disparador | Seleccionar la opción Buscar Restaurante |

##### Escenario Principal de Éxito 
* 1. El cliente escribe la palabra clave con la cual desea realizar la búsqueda.

##### Extensiones
* 2.1 Error de conexión
 * 2.1.1 La aplicación pierde la información al momento de escribir la palabra clave.
 * 2.1.2 Regresar y presionar de nuevo Buscar Restaurante.


---------------------------------------------------------------------------------------------------------------------
|[3.1.6 FrontOffice - Módulo 2](SRS-FO-Modulo-2)|[Índice](SRS-Index)|[3.1.8 FrontOffice - Módulo 4](SRS-FO-Modulo-4)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
