|[3.1.4 BackOffice - Módulo 4](SRS-BO-Modulo-4)|[Índice](SRS-Index)|[3.1.6 FrontOffice - Módulo 2](SRS-FO-Modulo-2)|
|----------------------------------------------|-------------------|-----------------------------------------------|
--------------------------------------------------------------------------------------------------------------------

### 3.1.5 FrontOffice - Módulo 1: Módulo para el registro y autenticación de usuarios

#### 3.1.5.1 Propósito

Este módulo proveerá al usuario los medios para registrar una cuenta de usuario, ingresar en la aplicación con dicha cuenta y modificar los datos de su perfil. También proveerá al sistema los mecanismo de autenticación y validación de los usuarios. 

#### 3.1.5.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_1_1 | El sistema deberá ... | Alta |
| FONDA_RF_FO_1_2 | El sistema deberá ... | Media |
| FONDA_RF_FO_1_3 | El sistema deberá ... | Baja |

#### 3.1.5.3 Casos de uso


| Identificador | FONDA_CU_FO_1_1 |
|-------------:|:------------|
| **Caso de uso** | Registro de cuenta de usuario |
| **Precondición** | La aplicación móvil no debe tener asociada una cuenta de usuario |
| **Condición final de éxito** | Cuenta de usuario creada |
| **Condición Final de Fallo** | No se crea la cuenta de usuario |
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario da click en el link de Solicitud de registro |

##### Escenario Principal de Éxito 
* 1. El usuario inserta su correo, contraseña y la confirmación de la contraseña. Procede a dar click en el botón de continuar.
* 2. La aplicación móvil enviá los datos del usuario al servicio web.
* 3. El servicio web asienta los datos del usuario en la base de datos, con estatus inactivo.
* 4. El servicio web enviá un Token de confirmación al correo asociado al usuario.
* 5. El servicio web responde a la aplicación con un mensaje de éxito.
* 6. La aplicación móvil muestra un mensaje al usuario informando que se envió un correo de activación de cuenta. El caso de uso termina.

##### Extensiones
* 1.1 El usuario inserto datos incorrectos.
	* 1.1.1 La aplicación móvil alerta los campos inválidos.
* 1.2 El usuario dio presiona el botón de cancelar.
	* 1.2.1 La aplicación regresara a la vista de inicio.
* 2.1 La aplicación no logra establecer conexión con el servicio web.
	* 2.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 3.1 El servicio web tuvo error al asentar los datos
	* 3.1.1 El servicio web responde a la aplicación con el error encontrado.
	* 3.1.2 La aplicación notifica al usuario el error.

***
| Identificador | FONDA_CU_FO_1_2 |
|-------------:|:------------|
| **Caso de uso** | Inicio de sesión de usuario |
| **Precondición** | La aplicación móvil no debe tener asociada una cuenta de usuario. <br> La cuenta de usuario debe estar registrada y activa |
| **Condición final de éxito** | Sesión de usuario iniciada |
| **Condición Final de Fallo** | Sesión de usuario no iniciada |
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | Inicio de la aplicación |

##### Escenario Principal de Éxito 
* 1. El usuario ingresa los datos de la cuenta y presiona el botón de acceder.
* 2. La aplicación enviá los datos al servicio web.
* 3. El servidor web verifica que los datos estén correctos.
* 4. El servidor web responde con un token de confirmación a la aplicación.
* 5. La aplicación guarda los datos en el sistema local del teléfono.
* 6. La aplicación ingresa a la ventana principal. El caso de uso termina.

##### Extensiones
* 1.1 El usuario inserto datos incorrectos.
	* 1.1.1 La aplicación móvil alerta los campos inválidos.
* 2.1 La aplicación no logra establecer conexión con el servicio web.
	* 2.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 3.1 El servicio web no valida los datos del usuario.
	* 3.1.1 El servicio web responde a la aplicación con el error encontrado.
	* 3.1.2 La aplicación notifica al usuario el error.

***
| Identificador | FONDA_CU_FO_1_3 |
|-------------:|:------------|
| **Caso de uso** | Nombre el caso de uso 3 |
| **Precondición** | Condición 1 del caso de uso.<br> Confición 2 del caso de uso |
| **Condición final de éxito** | Descripción de la conficion final de éxito |
| **Condición Final de Fallo** | Descripción de la conficion final de fallo
| **Actor(es) Primario(s)** | Actor 1<br>Actor 2 |
| **Disparador** | El usuario ingresa a la página. |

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

--------------------------------------------------------------------------------------------------------------------
|[3.1.4 BackOffice - Módulo 4](SRS-BO-Modulo-4)|[Índice](SRS-Index)|[3.1.6 FrontOffice - Módulo 2](SRS-FO-Modulo-2)|
|----------------------------------------------|-------------------|-----------------------------------------------|