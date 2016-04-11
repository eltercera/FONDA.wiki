|[3.1.1 BackOffice - Módulo 1](SRS-BO-Modulo-1)|[Índice](SRS-Index)|[3.1.3 BackOffice - Módulo 3](SRS-BO-Modulo-3)|
|----------------------------------------------|-------------------|----------------------------------------------|
-------------------------------------------------------------------------------------------------------------------

### 3.1.2 BackOffice - Módulo 2: Módulo para la gestión de restaurantes, comensales, mesas y geoposición

#### 3.1.2.1 Propósito

#### 3.1.2.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_2_1 | El sistema deberá agregar restaurantes.| Alta |
| FONDA_RF_BO_2_2 | El sistema deberá consultar restaurantes.| Alta |
| FONDA_RF_BO_2_3 | El sistema deberá activar restaurantes.| Alta |
| FONDA_RF_BO_2_4 |El sistema deberá desactivar restaurantes.| Media |
| FONDA_RF_BO_2_5 | El sistema deberá ... | Baja |

#### 3.1.2.3 Casos de uso

| Identificador | FONDA_CU_BO_2_1 |
|-------------:|:------------|
| Caso de uso | Crear restaurante |
| **Precondición** | El usuario ingresa al sistema con el rol de gerente<br> Confición 2 del caso de uso |
| **Condición final de éxito** | Se creó el restaurante|
| **Condición Final de Fallo** | No se pudo crear el restaurante
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El usuario selecciona el botón de crear restaurante|

##### Escenario Principal de Éxito 
* 1. El usuario ingresa al sistema
* 2. El usuario selecciona crear restaurate
* 3. El usuario llena los datos 
* 4. El usuario selecciona acceptar
* 5. El sistema informa que la operación se realizó con éxito 

##### Extensiones
* 3.1 El usuario no ingresa los datos obligatorios o los ingresa incorrectamente
 * 3.1.1 El sistema informa que debe ingresar todos los datos y en el formato correcto

***
| Identificador | FONDA_CU_BO_2_2 |
|-------------:|:------------|
| Caso de uso | Nombre el caso de uso 2 |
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
| Identificador | FONDA_CU_BO_2_3 |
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

-------------------------------------------------------------------------------------------------------------------
|[3.1.1 BackOffice - Módulo 1](SRS-BO-Modulo-1)|[Índice](SRS-Index)|[3.1.3 BackOffice - Módulo 3](SRS-BO-Modulo-3)|
|----------------------------------------------|-------------------|----------------------------------------------|
