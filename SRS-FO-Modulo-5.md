|[3.1.8 FrontOffice - Módulo 1](SRS-FO-Modulo-1)|[Índice](SRS-Index)|
|-----------------------------------------------|-------------------|
---------------------------------------------------------------------

### 3.1.9 FrontOffice - Módulo 5: Módulo para la gestión y pago de órdenes

#### 3.1.9.1 Propósito
El propósito del Módulo 5 para el FrontOffice es gestionar el pago de las órdenes por mesa de los clientes, con el fin de que el usuario pueda procesar el pago de la orden y consultar el historial de pagos realizados. Donde el usuario y el sistema son los principales actores. 

#### 3.1.9.2 Requerimientos funcionales


| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_5_1 | El sistema deberá mostrar el monto total y el detalle de las ordenes por mesa. | Alta |
| FONDA_RF_FO_5_2 | El sistema deberá manejar el registro de pago por tarjeta de crédito. | Alta |
| FONDA_RF_FO_5_3 | El sistema deberá manejar el registro del porcentaje de propinas. | Media |
| FONDA_RF_FO_5_4 | El sistema deberá procesar el pago de la orden. | Alta |
| FONDA_RF_FO_5_5 | El sistema deberá manejar el registro de los pagos realizados. | Alta |

#### 3.1.9.3 Casos de uso

| Identificador | FONDA_CU_FO_5_1 |
|-------------:|:------------|
| Caso de uso | Pedir Cierre de Cuenta |
| **Precondición** | Conexión de red <br> Registro de Orden |
| **Condición final de éxito** | Mostrar las ordenes por mesa. |
| **Condición Final de Fallo** | No se muestran las ordenes.
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El usuario realiza la orden. |

##### Escenario Principal de Éxito 
* 1. El usuario Selecciona la opción “Ordenes” →”Cerrar Cuenta”
* 2. El sistema despliega los detalles de la orden por mesa. El Caso de uso termina.

##### Extensiones
* 1.1 No se puede cerrar la cuenta.
 * 1.1.1 El sistema muestra un mensaje informativo “La cuenta no puede ser cerrada”.

***
| Identificador | FONDA_CU_FO_5_1 |
|-------------:|:------------|
| Caso de uso | Consultar historial de ordenes por mesa |
| **Precondición** | Conexión de red.<br> Pedir Cierre de Cuenta. |
| **Condición final de éxito** | Realizar Pago |
| **Condición Final de Fallo** | No se muestra el detalle.
| **Actor(es) Primario(s)** | Sistema |
| Disparador | El usuario pide el cierre de la cuenta. |

##### Escenario Principal de Éxito 
* 1. El sistema deberá  Mostrar las ordenes por mesa.
* 2. El sistema permitirá que se realice el pago. El Caso de uso termina.

##### Extensiones
* 1.1 No se muestra el detalle de las ordenes.
 * 1.1.1 El sistema muestra un mensaje informativo “La mesa no posee ordenes”.
* 2.1 No se permite realizar el pago de la orden.
 * 2.1.1 El sistema muestra un mensaje informativo “No se puede ir al siguiente paso”.

***
| Identificador | FONDA_CU_FO_5_2 |
|-------------:|:------------|
| Caso de uso | Registro de tarjeta de crédito |
| **Precondición** | Conexión de red <br> Registro de Usuario |
| **Condición final de éxito** | Registrar una tarjeta de crédito para el pago de la orden. |
| **Condición Final de Fallo** | No se registra la tarjeta. |
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El actor selecciona la opción de "Menú" → "Órdenes" → "Cerrar Cuenta". |

##### Escenario Principal de Éxito 
* 1. El usuario Selecciona la opción “Ordenes” → ”Cerrar Cuenta” → "Confirmar Pago".
* 2. El sistema muestra campos para agregar número de tarjeta de crédito, número de cvv, nombre y número de cédula del tarjeta habiente y fecha de vencimiento de la tarjeta.
* 3. El sistema registra la tarjeta para ser usada posteriormente en el pago de una orden. El caso de uso termina.

##### Extensiones
* 2.1 No se puede registrar la tarjeta.
 * 2.1.1 El sistema verifica si algún campo esta vacío, de ser así muestra un mensaje informativo “Todos los campos son requeridos”. 
 * 2.1.2 En cualquier otro caso el sistema muestra un mensaje informativo “Ha ocurrido un error con el registro de la tarjeta”.El caso de uso termina.

***
| Identificador | FONDA_CU_FO_5_3 |
|-------------:|:------------|
| Caso de uso | Dejar Propina |
| **Precondición** | Conexión de red <br> Realizar Pago |
| **Condición final de éxito** | Añadir o no propina a la cuenta a pagar. |
| **Condición Final de Fallo** | No se puede realizar la operación.
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El usuario realiza el pago de la orden. |

##### Escenario Principal de Éxito 
* 1. El usuario Selecciona la opción “Realizar Pago” →”Ver Resumen” →”Dejar Propina”
* 2. El sistema añade el monto de la propina al total. El Caso de uso termina.

##### Extensiones
* 2.1 No se puede añadir la propina.
 * 2.1.1 El sistema muestra un mensaje informativo “La propina no puede ser añadida”.

***
| Identificador | FONDA_CU_FO_5_4 |
|-------------:|:------------|
| Caso de uso | Registro del pago de la orden |
| **Precondición** | Conexión de red <br> Registro de Usuario <br> Poseer orden activa |
| **Condición final de éxito** | Registrar el pago de la orden y propina. |
| **Condición Final de Fallo** | No se procesa el pago. |
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El actor selecciona la opción de "Menú" → "Órdenes" → "Cerrar Cuenta". |

##### Escenario Principal de Éxito 
* 1. El usuario Selecciona la opción “Ordenes” → ”Cerrar Cuenta” → "Confirmar Pago".
* 2. El sistema despliega el monto de la orden, número de tarjeta de crédito a utilizar para el pago y campo para asignar porcentaje de propina. 
* 3. El sistema procesa/registra el pago. El caso de uso termina.

##### Extensiones
* 3.1 No se puede procesar/registrar el pago.
 * 3.1.1 El sistema muestra un mensaje informativo “El pago no puede ser procesado en esos momentos”. El caso de uso termina.


***
| Identificador | FONDA_CU_FO_5_3 |
|-------------:|:------------|
| Caso de uso | Nombre el caso de uso 3 |
| **Precondición** | Condición 1 del caso de uso.<br> Confición 2 del caso de uso |
| **Condición final de éxito** | Descripción de la conficion final de éxito |
| **Condición Final de Fallo** | Descripción de la conficion final de fallo
| **Actor(es) Primario(s)** | Actor 1<br>Actor 2 |
| Disparador | El usuario ingresa a la página. |

##### Escenario Principal de Éxito 
* 1. Paso 1.
* 2. Paso 2.
* 3. Paso 3. El Caso de uso termina.

##### Extensiones
* 2.1 Extension 1 del paso 2.
 * 2.1.1 Paso 1
 * 2.1.2 Paso 2
* 2.2 Extension 2 del paso 2.
 * 2.2.1 Paso 1


***
| Identificador | FONDA_CU_FO_5_6 |
|-------------:|:------------|
| Caso de uso | Consultar el historial de pagos de la orden |
| **Precondición** | Conexión de red. <br> Registro de usuario. <br> Realizar el pago de la cuenta. |
| **Condición final de éxito** | Visualización del registro de los pagos realizados por el cliente |
| **Condición Final de Fallo** | No se muestra el historial de los pagos realizados por el cliente.
| **Actor(es) Primario(s)** | Usuario|
| Disparador | El actor selecciona la opción de “Menú”  Órdenes”  “Consultar Mis Pagos”. |

##### Escenario Principal de Éxito 
* 1. El actor selecciona la opción “Menú”  “Órdenes”  “Consultar Mis Pagos”.
* 2. El sistema despliega una lista con todos los pagos de cuentas cargados del usuario.
* 3. El actor presiona en el pago que desea consultar.
* 4. El sistema muestra los datos de los pagos a cuentas, como el monto cancelado, fecha y hora de realización del pago, nombre del restaurant y datos del usuario. El Caso de uso termina.

##### Extensiones
* 1.1 El actor presiona el botón de regreso.
 * 1.1.1 Se regresa a la página de consultar el historial de pagos de cuentas. El CU termina.


---------------------------------------------------------------------
|[3.1.8 FrontOffice - Módulo 1](SRS-FO-Modulo-1)|[Índice](SRS-Index)|
|-----------------------------------------------|-------------------|
