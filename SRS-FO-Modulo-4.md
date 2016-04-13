|[3.1.7 FrontOffice - Módulo 3](SRS-FO-Modulo-3)|[Índice](SRS-Index)|[3.1.9 FrontOffice - Módulo 5](SRS-FO-Modulo-5)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
---------------------------------------------------------------------------------------------------------------------

### 3.1.8 FrontOffice - Módulo 4: Módulo de reserva de mesa y arribo al restaurante

#### 3.1.8.1 Propósito

Este módulo suministrará al cliente los medios para reservar una mesa en un restaurante determinado, en tal caso de que haya alguna mesa disponible en la fecha y hora, y con la capacidad para el número de comensales indicados por el usuario. También se le avisará al usuario si su mesa está lista o no, al momento de su llegada.

#### 3.1.8.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_4_1 | El sistema deberá facilitarle al usuario un formulario donde él pueda seleccionar la fecha y hora de reserva y el número de comensales. | Alta |
| FONDA_RF_FO_4_2 | El sistema deberá proporcionar al cliente, una lista de todas las reservaciones activas. | Media |
| FONDA_RF_FO_4_3 | El sistema deberá detectar la llegada del cliente al restaurante y notificarle si su mesa está lista. | Alta |

#### 3.1.8.3 Casos de uso

| Identificador | FONDA_CU_FO_4_1 |
|-------------:|:------------|
| Caso de uso | Facilitar al usuario un formulario de reserva |
| **Precondición** | Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet. |
| **Condición final de éxito** |El cliente podrá seleccionar fecha, hora y número de comensales y logrará reservar en el restaurante determinado exitosamente. |
| **Condición Final de Fallo** | El cliente no logró reservar.
| **Actor(es) Primario(s)** | Cliente |
| Disparador | Seleccionar “Reservar”  en la página de la información del restaurante. |

##### Escenario Principal de Éxito 
* 1. Después de haberse logueado, el cliente selecciona “Buscar Restaurantes”.
* 2. El cliente selecciona un restaurante específico. 
* 3. El cliente selecciona una fecha, una hora y el número de comensales.
* 4. El cliente presiona “Reservar”.
* 5. La aplicación muestra un mensaje por pantalla, indicando que la reservación fue exitosa.
El Caso de uso termina.

##### Extensiones
* 2.1	No se puede realizar la reserva.
* 2.1.1	El sistema verifica si algún campo está vacío, de ser así muestra un mensaje informativo “Debe llenar todos los campos”
* 2.1.2	En caso de no haber mesas disponibles, el sistema muestra un mensaje informativo “No se puede reservar, ya que no hay mesas disponibles”.
* 2.1.3	Dada otra situación, el sistema muestra un mensaje informativo “Hubo un error realizando su reservación”


***
| Identificador | FONDA_CU_FO_4_2 |
|-------------:|:------------|
| Caso de uso | Consultar reservas hechas por el cliente. |
| **Precondición** | Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet. <br> El cliente debió realizar reservas en algún restaurante. |
| **Condición final de éxito** | Se le mostró al usuario la lista de restaurantes donde tiene reservas activas. |
| **Condición Final de Fallo** | El cliente no podrá ver las reservas activas.
| **Actor(es) Primario(s)** | Cliente |
| Disparador | Seleccionar “Reservas” en el menú principal. |

##### Escenario Principal de Éxito 
* 1. El cliente selecciona “Reservas” en el menú principal de la aplicación móvil.
* 2. La aplicación muestra una lista con todas las reservas del cliente.


##### Extensiones
* 2.1	No se puede acceder a la lista de reservas.
 * 2.1.1 El sistema muestra un mensaje informativo “Hubo un error consultando sus reservaciones”


***
| Identificador | FONDA_CU_FO_4_3 |
|-------------:|:------------|
| Caso de uso | Detectar llegada del cliente al restaurante y notificación del estado de su mesa. |
| **Precondición** | Haberse logueado en la aplicación y/o registrarse en el sistema.<br> El cliente deberá tener conexión a internet. <br> El cliente debió realizar reservas en algún restaurante. |
| **Condición final de éxito** | Se le notificará al cliente si su mesa está lista. |
| **Condición Final de Fallo** | El cliente no obtendrá notificación alguna.
| **Actor(es) Primario(s)** | Cliente |
| Disparador | Detección automática de la geolocalización del cliente, dentro del diámetro de la ubicación del restaurante. |

##### Escenario Principal de Éxito 
* 1. La aplicación muestra una notificación por pantalla, mencionando cuál es el estado de la mesa del cliente (“Su mesa está lista”, “Su mesa estará lista en breve”).

##### Extensiones
* 2.1 La notificación del estado de la mesa, no llega al cliente.

---------------------------------------------------------------------------------------------------------------------
|[3.1.7 FrontOffice - Módulo 3](SRS-FO-Modulo-3)|[Índice](SRS-Index)|[3.1.9 FrontOffice - Módulo 5](SRS-FO-Modulo-5)|
|-----------------------------------------------|-------------------|-----------------------------------------------|
