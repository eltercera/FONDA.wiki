|[3.1.3 BackOffice - Módulo 3](SRS-BO-Modulo-3)|[Índice](SRS-Index)|[3.1.5 BackOffice - Módulo 1](SRS-FO-Modulo-1)|
|----------------------------------------------|-------------------|----------------------------------------------|
-------------------------------------------------------------------------------------------------------------------

### 3.1.4 BackOffice - Módulo 4: Módulo para la gestión de caja

#### 3.1.4.1 Propósito

Este módulo proveera a los usuarios del sistema los medios para gestionar la caja del restaurante,<br> como realizar los pagos de sus pedidos, facturación, entre otros.

#### 3.1.4.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_4_1 | El sistema debera permitir la apertura de la caja <br> y el cierre de la misma. | Alta |
| FONDA_RF_BO_4_2 | El sistema debera permitir la creacion de la factura al cierre de la orden. | Alta |
| FONDA_RF_BO_4_3 | El sistema debera permitir la consulta de la factura. | Media |
| FONDA_RF_BO_4_4 | El sistema debera permitir la anular la factura en caso de modificacion. | Media |
| FONDA_RF_BO_4_5 | El sistema debera permitir el pago de la orden | Alta |
| FONDA_RF_BO_4_6 | El sistema debera permitir crear la orden. | Alta |
| FONDA_RF_BO_4_7 | El sistema debera permitir editar la orden. | Alta |

#### 3.1.4.3 Casos de uso####

| Identificador | FONDA_CU_BO_4_1 |
|-------------:|:------------|
| **Caso de uso** | Apertura de la Caja |
| **Precondición** | El usuario debe ser de tipo empleado. |
| **Condición final de éxito** | El usuario realiza efectivamente la apertura de la Caja. |
| **Condición Final de Fallo** | El usuario no logra aperturar la Caja. |
| **Actor(es) Primario(s)** | Usuario empleado <br> Usuario administrador |
| **Disparador** | El usuario selecciona dentro de su sesion la opcion "abrir caja" |

##### Escenario Principal de Éxito
* 1. El usuario selecciona la opcion de abrir caja.
* 2. El sistema despliega un cuadro con la informacion de la nueva caja.
* 3. El Caso de uso termina.

##### Extensiones
* 1.1 La caja ya ha sido abierta y no se ha cerrado.
 * 1.1.1 El sistema despliega un mensaje. "La caja ya ha sido abierta".

***
| Identificador | FONDA_CU_BO_4_2 |
|-------------:|:------------|
| **Caso de uso** | Cierre de la Caja. |
| **Precondición** | El usuario debe ser de tipo empleado. |
| **Condición final de éxito** | El usuario realiza efectivamente el cierre de la Caja. |
| **Condición Final de Fallo** | El usuario no logra cerrar la Caja. |
| **Actor(es) Primario(s)** | Usuario empleado <br> Usuario administrador. |
| **Disparador** | El usuario selecciona dentro de su sesion la opcion "cerrar caja". |

##### Escenario Principal de Éxito
* 1. El usuario selecciona la opcion de cerrar caja.
* 2. El sistema despliega un cuadro con un mensaje resumiendo los datos de la caja. 
* 3. El CU termina. 

##### Extensiones
* 2.1 La caja aun no ha sido utilizada.
 * 2.1.1 El sistema despliega un mensaje indicando que la caja aun no ha sido utilizada.
 * 2.1.2 La caja es cerrada.

***
| Identificador | FONDA_CU_BO_4_3 |
|-------------:|:------------|
| **Caso de uso** | Crear Orden. |
| **Precondición** | Debe estar logeado el usuario. |
| **Condición final de éxito** | El usuario logra crear una orden. |
| **Condición Final de Fallo** | El sistema falla al generar la orden. |
| **Actor(es) Primario(s)** | Cualquier tipo de Usuario. |
| **Disparador** | El usuario hace click sobre la opcion "Ordenar" tras seleccionar su orden. |

##### Escenario Principal de Éxito
* 1. El usuario selecciona la opcion "Generar nueva orden". 
* 2. El sistema despliega una ventana con las opciones del Menu.
* 3. El usuario selecciona los items del menu que desea ordenar.
* 4. El usuario selecciona la opcion "Ordenar". 
* 5. El CU termina.

##### Extensiones
* 3.1 El usuario no selecciono ningun item.
 * 3.1.1 El sistema despliega una ventana con el mensaje "No se ha seleccionado nada".
 
***
| Identificador | FONDA_CU_BO_4_4 |
|-------------:|:------------|
| **Caso de uso** | Modificar Orden |
| **Precondición** | El usuario debe estar logeado .<br>Debe existir una orden creada. |
| **Condición final de éxito** | El usuario realiza efectivamente la modificacion de la orden. |
| **Condición Final de Fallo** | El usuario no logra modificar su orden. |
| **Actor(es) Primario(s)** | Cualquier tipo de usuario. |
| **Disparador** | El usuario selecciona dentro de su sesion la opcion "Modificar orden" |

##### Escenario Principal de Éxito
* 1. El usuario selecciona la opcion "Modificar orden". 
* 2. El sistema despliega una ventana con las opciones del Menu.
* 3. El usuario selecciona los items del menu que desea ordenar.
* 4. El usuario selecciona la opcion "Ordenar".
* 5. El CU termina. 

##### Extensiones
* 4.1 El usuario no selecciono ningun item.
 * 4.1.1 El sistema despliega una ventana con el mensaje "No se han seleccionado modificaciones".  
 
***
| Identificador | FONDA_CU_BO_4_5 |
|-------------:|:------------|
| **Caso de uso** | Cierre de la Orden |
| **Precondición** | El usuario debe estar logeado .<br>Debe existir una orden creada. |
| **Condición final de éxito** | El usuario realiza efectivamente el cierre de la orden y paga. |
| **Condición Final de Fallo** | El usuario no logra pagar o cerrar la orden. |
| **Actor(es) Primario(s)** | Cualquier tipo de usuario. |
| **Disparador** | El usuario selecciona dentro de su sesion la opcion "Pagar" |

##### Escenario Principal de Éxito
* 1. El usuario selecciona la opcion "Pagar". 
* 2. El sistema despliega una lista con los metodos de pago.
* 3. El usuario selecciona su metodo de pago.
* 4. El sistema despliega una ventana con la factura.
* 5. El usuario selecciona la opcion "Confirmar pago". 
* 6. La orden es cerrada. 
* 7. El CU termina. 

##### Extensiones
* 5.1 El usuario selecciona "Pago en efectivo".
 * 5.1.1 El sistema despliega una ventana con el mensaje "Un empleado pronto le atendera". 
 
***
| Identificador | FONDA_CU_BO_4_6 |
|-------------:|:------------|
| **Caso de uso** | Consultar factura |
| **Precondición** | El usuario debe estar logeado .<br>Debe existir una orden creada. <br> Esta orden debe estar cerrada. |
| **Condición final de éxito** | El usuario realiza efectivamente la consulta de su factura. |
| **Condición Final de Fallo** | El usuario no logra consultar la factura deseada. |
| **Actor(es) Primario(s)** | Cualquier tipo de usuario. |
| **Disparador** | El usuario selecciona dentro de la orden la opcion "Consultar factura" |

##### Escenario Principal de Éxito
* 1. El usuario selecciona la orden.
* 2. El usuario selecciona la opcion ver factura.
* 3. El sistema despliega su factura. 
* 4. El CU termina. 

##### Extensiones
* 3.1 El usuario selecciona generar pdf.
 * 3.1.1 El sistema genera un pdf de la factura.
 
***
| Identificador | FONDA_CU_BO_4_7 |
|-------------:|:------------|
| **Caso de uso** | Anular factura |
| **Precondición** | El usuario debe estar logeado .<br>Debe existir una orden creada. <br> Esta orden debe estar cerrada. |
| **Condición final de éxito** | El usuario realiza efectivamente la anulacion de la factura. |
| **Condición Final de Fallo** | El usuario no logra anular la factura. |
| **Actor(es) Primario(s)** | Usuario empleado y usuario administrador. |
| **Disparador** | El usuario selecciona dentro de su sesion la opcion "Anular factura" |

##### Escenario Principal de Éxito
* 1. El usuario selecciona la orden. 
* 2. El usuario selecciona la opcion "Anular factura".
* 4. El sistema despliega una ventana con la factura.
* 5. El usuario selecciona la opcion "Confirmar eliminacion". 
* 6. La factura es anulada. 
* 7. El CU termina. 

##### Extensiones
* 3.1 
 
-------------------------------------------------------------------------------------------------------------------
|[3.1.3 BackOffice - Módulo 3](SRS-BO-Modulo-3)|[Índice](SRS-Index)|[3.1.5 BackOffice - Módulo 1](SRS-FO-Modulo-1)|
|----------------------------------------------|-------------------|----------------------------------------------|
