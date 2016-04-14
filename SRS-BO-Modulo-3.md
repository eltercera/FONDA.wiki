|[3.1.2 BackOffice - Módulo 2](SRS-BO-Modulo-2)|[Índice](SRS-Index)|[3.1.4 BackOffice - Módulo 4](SRS-BO-Modulo-4)|
|----------------------------------------------|-------------------|----------------------------------------------|
-------------------------------------------------------------------------------------------------------------------

### 3.1.3 BackOffice - Módulo 3: Módulo para la gestión de menú, recomendaciones y precios

#### 3.1.3.1 Propósito

El propósito del Módulo 3 es gestionar el menú de cada uno de los restaurantes con el fin de agregar, modificar y desactivar  menú y platillos junto a las recomendaciones del día con su respectivo precio. Todo esto es controlado por un usuario administrador del restaurante que está asociado al sistema.

#### 3.1.3.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_3_1 | El sistema deberá agregar platillos a un menú junto a su descripción, precio y respectiva foto| Alta |
| FONDA_RF_BO_3_2 | El sistema deberá agregar, activar o inactivar un menú de un restaurant| Media |
| FONDA_RF_BO_3_3 | El sistema deberá modificar platillos de un menú| Alta |
| FONDA_RF_BO_3_4 | El sistema deberá activar o inactivar  platillos que serán visualizados en el menú del respectivo restaurant| Alta|
| FONDA_RF_BO_3_5 | El sistema deberá activar o inactivar  la opción de sugerencia del día de un platillo en específico del menú del restaurant | Alta |

#### 3.1.3.3 Casos de uso

| Identificador | FONDA_CU_BO_3_1 |
|-------------:|:------------|
| Caso de uso | Agregar Platillo | 
| **Precondición** | El restaurant debe estar registrado en el sistema.<br> El usuario administrador del restaurant debe loggearse |
| **Condición final de éxito** | El platillo fue agregado con éxito a la categoría del restaurant |
| **Condición Final de Fallo** | no se pudo agregar el platillo a la catgoría del menú
| **Actor(es) Primario(s)** | Administrador del restaurant|
| Disparador | El usuario ingresa a la función de agregar platillo. |

##### Escenario Principal de Éxito 
* 1. El usuario administrador del restaurante debe loggearse.
* 2. El usuario administrador debe seleccionar la opción  agregar platillo.
* 3. El usuario administrador debe agregar nombre, descripción, precio, foto del platillo y la categoría del menú.
* 4. El sistema verifica la información suministrada.
* 5. El usuario administrador debe seleccionar el botón aceptar para subir el platillo al menú.

##### Extensiones
* 1.1 El sistema muestra un mensaje solicitando que selecciones el menú a que le quieres agregar el platillo.
* 2.1 El usuario administrador deja campos vacíos.
	*     2.1.1 El sistema muestra un mensaje solicitando llenar el/los campo(s) vacío(s).
	*     2.1.2 El usuario administrador llena el/los campo(s) vacío(s).

***
| Identificador | FONDA_CU_BO_3_2 |
|-------------:|:------------|
| Caso de uso | Ver Categoría del menú|
| **Precondición** | El restaurant debe estar registrado en el sistema.<br> El usuario administrador del restaurant debe loggearse. <br> la categoría del menú debe tener platillos agregados.|
| **Condición final de éxito** | El usuario administrador del restaurante puede visualizar la categoría del menú con sus respectivos platos.|
| **Condición Final de Fallo** | El usuario administrador del restaurante no puede visualizar la categoría del menú con sus platillos.
| **Actor(es) Primario(s)** | Administrador del restaurant|
| Disparador | El usuario ingresa a la función de ver menú. |

##### Escenario Principal de Éxito 
* 1. El usuario administrador del restaurante debe loggearse.
* 2. El usuario administrador debe seleccionar la opción de ver categoría.  

***
| Identificador | FONDA_CU_BO_3_3 |
|-------------:|:------------|
| Caso de uso | Modificar Platillo | 
| **Precondición** | El restaurant debe estar registrado en el sistema.<br> El usuario administrador del restaurant debe loggearse. <br> El restaurante debe tener agregados platillos a la categoría del menú. |
| **Condición final de éxito** | El platillo fue modificado con éxito en la categoría del menú del restaurant |
| **Condición Final de Fallo** | no se pudo modificar el platillo en la categoría del menú
| **Actor(es) Primario(s)** | Administrador del restaurant|
| Disparador | El usuario ingresa a la función de modificar platillo. |

##### Escenario Principal de Éxito 
* 1. El usuario administrador del restaurante debe loggearse.
* 2. El usuario administrador debe seleccionar la opción de modificar platillo.
* 3. El usuario administrador debe seleccionar la categoría del menú donde quiere modificar platillo.
* 4. El usuario administrador debe seleccionar el platillo que quiere modificar.
* 5. El usuario administrador debe modificar los datos del platillo (nombre, descripción, precio, foto), también puede activar o inactivar un platillo.
* 6. El usuario administrador debe seleccionar el botón aceptar para subir los cambios del platillo al menú.

##### Extensiones
* 1.1 El sistema muestra un mensaje solicitando que selecciones el menú a que le quieres modificar el platillo.
* 2.1 El usuario administrador deja campos vacíos.
	*2.1.2 El sistema muestra un mensaje solicitando llenar el/los campo(s) vacío(s).
	*2.1.3 El usuario administrador llena el/los campo(s) vacío(s).

***
| Identificador | FONDA_CU_BO_3_4 |
|-------------:|:------------|
| Caso de uso | Sugerencias del día | 
| **Precondición** | El restaurant debe estar registrado en el sistema.<br> El usuario administrador del restaurant debe loggearse. <br> El menú debe tener platillos agregados.|
| **Condición final de éxito** | El usuario administrador del restaurante puede o no sugerir un platillo en el menú del restaurante.|
| **Condición Final de Fallo** | El usuario administrador del restaurante no pudo realizar cambios en la sugerencia del menú del restaurante.
| **Actor(es) Primario(s)** | Administrador del restaurant|
| Disparador | El usuario ingresa a la función de ver categoría. |

##### Escenario Principal de Éxito 
* 1. El usuario administrador del restaurante debe loggearse.
* 2. El usuario administrador debe seleccionar la opción de ver categoría. 
* 3. El usuario administrador debe ubicar el platillo que quiere sugerir. 
* 4. El usuario administrador debe marcar la opción sugerencia del día en el platillo.

***
| Identificador | FONDA_CU_BO_3_5 |
|-------------:|:------------|
| Caso de uso | Agregar categoría |
| **Precondición** | El restaurant debe estar registrado en el sistema.<br> El usuario administrador del restaurant debe loggearse |
| **Condición final de éxito** | La categoría fue agregado con éxito al menú del restaurant |
| **Condición Final de Fallo** | no se pudo agregar categoría
| **Actor(es) Primario(s)** | Administrador del restaurant|
| Disparador | El usuario ingresa a la función de agregar categoría. |

##### Escenario Principal de Éxito 
* 1. El usuario administrador del restaurante debe loggearse.
* 3. El usuario administrador debe seleccionar la opción de agregar categoría.
* 4. El usuario administrador debe agregar nombre de la categoría.
* 5. El usuario administrador debe seleccionar el botón aceptar para subir la categoría al menú.

##### Extensiones
* 2.1 El usuario administrador deja campos vacíos.
	*2.1.2 El sistema muestra un mensaje solicitando llenar el/los campo(s) vacío(s).
	*2.1.3 El usuario administrador llena el/los campo(s) vacío(s).

***
| Identificador | FONDA_CU_BO_3_6 |
|-------------:|:------------|
| Caso de uso | Modificar categoría | 
| **Precondición** | El restaurant debe estar registrado en el sistema.<br> El usuario administrador del restaurant debe loggearse. <br> El restaurante debe tener agregada la categoría al menú. |
| **Condición final de éxito** | La categoría fue modificada exitosamente |
| **Condición Final de Fallo** | no se pudo modificar la categoría
| **Actor(es) Primario(s)** | Administrador del restaurant|
| Disparador | El usuario ingresa modificar categoría. |

##### Escenario Principal de Éxito 
* 1. El usuario administrador del restaurante debe loggearse.
* 2. El usuario administrador debe seleccionar la opción de modificar categoría.
* 3. El usuario administrador debe seleccionar la categoría.
* 4. El usuario administrador puede modificar nombre de la categoría, estatus de la categoría (activo o inactivo), agregar o quitar platillos de la categoría.
* 5. El usuario administrador debe seleccionar el botón aceptar para subir los cambios.

-------------------------------------------------------------------------------------------------------------------
|[3.1.2 BackOffice - Módulo 2](SRS-BO-Modulo-2)|[Índice](SRS-Index)|[3.1.4 BackOffice - Módulo 4](SRS-BO-Modulo-4)|
|----------------------------------------------|-------------------|----------------------------------------------|

