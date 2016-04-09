|[3.1.8 FrontOffice - Módulo 1](SRS-FO-Modulo-1)|[Índice](SRS-Index)|
|-----------------------------------------------|-------------------|
---------------------------------------------------------------------

### 3.1.9 FrontOffice - Módulo 5: Módulo para la gestión y pago de órdenes

#### 3.1.9.1 Propósito

#### 3.1.9.2 Requerimientos funcionales


| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_5_1 | El sistema deberá mostrar el monto total y el detalle de las ordenes por mesa. | Alta |
| FONDA_RF_FO_5_2 | El sistema deberá procesar el pago de la orden. | Alta |
| FONDA_RF_FO_5_3 | El sistema deberá manejar el registro del porcentaje de propinas. | Alta |
| FONDA_RF_FO_5_4 | El sistema deberá manejar el registro de pago por tarjeta de crédito. | Alta |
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
| Caso de uso | Mostrar las ordenes por mesa |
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

---------------------------------------------------------------------
|[3.1.8 FrontOffice - Módulo 1](SRS-FO-Modulo-1)|[Índice](SRS-Index)|
|-----------------------------------------------|-------------------|
