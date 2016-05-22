|[3.1.4 BackOffice - Módulo 4](SRS-BO-Modulo-4)|[Índice](SRS-Index)|[3.1.6 FrontOffice - Módulo 2](SRS-FO-Modulo-2)|
|----------------------------------------------|-------------------|-----------------------------------------------|
--------------------------------------------------------------------------------------------------------------------

### 3.1.5 FrontOffice - Módulo 1: Módulo para el registro y autentificación de usuarios

#### 3.1.5.1 Propósito

Este módulo proveerá al usuario los medios para registrar una cuenta de usuario, ingresar en la aplicación con dicha cuenta y modificar los datos de su perfil. También proveerá al sistema los mecanismo de autentificación y validación de los usuarios.

#### 3.1.5.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_1_1 | El sistema deberá permitir el registro de una cuenta de usuario | Alta |
| FONDA_RF_FO_1_2 | El sistema deberá asentar la sesión de una cuenta de usuario en el dispositivo móvil | Alta |
| FONDA_RF_FO_1_3 | El sistema deberá comprobar el inicio de sesión de solo una cuenta de usuario a la vez | Media |
| FONDA_RF_FO_1_4 | El sistema deberá permitir al usuario gestionar los perfiles asociados a su cuenta | Media |
| FONDA_RF_FO_1_5 | El sistema deberá permitir al usuario solicitar una nueva contraseña en caso de olvidarla | Media |
| FONDA_RF_FO_1_6 | El sistema deberá permitir el cierre de  sesión de la cuenta de usuario | Baja |

#### 3.1.5.3 Casos de uso


| Identificador | FONDA_CU_FO_1_1 |
|-------------:|:------------|
| **Caso de uso** | Registro de cuenta de usuario |
| **Precondición** | La aplicación móvil no debe tener asociada una cuenta de usuario |
| **Condición final de éxito** | Cuenta de usuario creada |
| **Condición Final de Fallo** | No se crea la cuenta de usuario |
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario da click en el botón "Registrarse" |

##### Escenario Principal de Éxito
* 1. El usuario inserta su correo, contraseña y la confirmación de la contraseña. Procede a dar click en el botón "Registrarse".
* 2. La aplicación móvil enviá los datos del usuario al servicio web.
* 3. El servicio web asienta los datos del usuario en la base de datos.
* 4. El servicio web responde con la confirmación de la solicitud.
* 5. La aplicación móvil muestra un mensaje al usuario informando que se envió un correo de activación de cuenta. El caso de uso termina.

##### Extensiones
* 1.1 El usuario inserto datos incorrectos.
	* 1.1.1 La aplicación móvil alerta los campos inválidos.
* 1.2 El usuario dio presiona el botón de atrás.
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
| **Precondición** | La aplicación móvil no debe tener asociada una cuenta de usuario. <br> La cuenta de usuario debe estar registrada |
| **Condición final de éxito** | Sesión de usuario iniciada |
| **Condición Final de Fallo** | Sesión de usuario no iniciada |
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | Inicio de la aplicación |

##### Escenario Principal de Éxito
* 1. El usuario ingresa los datos de la cuenta y presiona el botón "Iniciar Sesión".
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
| **Caso de uso** | Cierre de sesión de usuario |
| **Precondición** | Sesión de usuario iniciada |
| **Condición final de éxito** | Cierre de la sesión de usuario en el dispositivo móvil |
| **Condición Final de Fallo** | No se cierra la sesión del usuario en el dispositivo móvil.
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario presiona el botón "Cerrar sesión".|

##### Escenario Principal de Éxito
* 1. La aplicación solicita al servicio web eliminar el token de sesión.
* 2. El servicio web responde con la confirmación de la solicitud.
* 3. La aplicación elimina el token sesión.
* 4. La aplicación muestra la vista de inicio. El caso de uso termina

##### Extensiones
* 1.1 La aplicación no logra establecer conexión con el servicio web.
	* 1.1.1 La aplicación mostrara el mensaje de error de conexión.

***
| Identificador | FONDA_CU_FO_1_4 |
|-------------:|:------------|
| **Caso de uso** | Modificación de perfil de usuario |
| **Precondición** | Sesión de usuario iniciada |
| **Condición final de éxito** | Cambio de los datos del usuario. |
| **Condición Final de Fallo** | No se cambian los datos del usuario
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario selecciona el perfil que quiere modificar en la pantalla de perfiles. |

##### Escenario Principal de Éxito
* 1. La aplicación muestra el formulario con los datos del perfil.
* 2. El usuario modifica la información de los datos a cambiar.
* 3. El usuario presiona el botón "Guardar"
* 2. La aplicación enviá al servicio web la solicitud de cambio de información del perfil de usuario.
* 3. El servicio web asienta las modificaciones.
* 4. El servicio web responde con la de confirmación de los cambios
* 5. La aplicación muestra el mensaje de confirmación. El caso de uso termina. El caso de uso termina.

##### Extensiones
* 1.1 El usuario inserto datos incorrectos.
	* 1.1.1 La aplicación móvil alerta los campos inválidos.
* 2.1 La aplicación no logra establecer conexión con el servicio web.
	* 2.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 3.1 El servicio web no asienta las modificaciones.
	* 3.1.1 El servicio web responde a la aplicación con el error encontrado.
	* 3.1.2 La aplicación notifica al usuario el error.

***
| Identificador | FONDA_CU_FO_1_5 |
|-------------:|:------------|
| **Caso de uso** | Agregar perfil a la cuenta de usuario |
| **Precondición** | Sesión de usuario iniciada |
| **Condición final de éxito** | Agregar un perfil de usuario |
| **Condición Final de Fallo** | No se agrega un perfil de usuario |
| **Actor(es) Primario(s)** | Usuario  |
| **Disparador** | El usuario presiona el botón identificado con el símbolo "+" en la pantalla de perfiles |

##### Escenario Principal de Éxito
* 1. La aplicación muestra el formulario para llenar los datos del perfil.
* 2. El usuario ingresa la información necesaria que solicita el formulario.
* 3. El usuario presiona el botón "Guardar"
* 4. La aplicación enviá al servicio web la solicitud de creación de perfil con los datos ingresados.
* 5. El servicio web asienta el perfil en la base de datos.
* 6. El servicio web responde con un mensaje de confirmación de la solicitud.
* 7. La aplicación actualiza la lista de perfiles.
* 8. La aplicación regresa a la pantalla de perfiles. El caso de uso termina.

##### Extensiones
* 1.1 El usuario da click en el botón de atrás.
	* 1.1.1 La aplicación regresa a la pantalla de perfiles.
* 2.1 La aplicación no logra establecer conexión con el servicio web.
	* 2.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 3.1 El servicio web no asienta las modificaciones.
	* 3.1.1 El servicio web responde a la aplicación con el error encontrado.
	* 3.1.2 La aplicación notifica al usuario el error.

***
| Identificador | FONDA_CU_FO_1_6 |
|-------------:|:------------|
| **Caso de uso** | Eliminar perfil de la cuenta de usuario |
| **Precondición** | Sesión de usuario iniciada |
| **Condición final de éxito** | Elimina un perfil de usuario |
| **Condición Final de Fallo** | No se elimina el perfil de usuario |
| **Actor(es) Primario(s)** | Usuario  |
| **Disparador** | El usuario mantiene presiona el perfil a eliminar para seleccionarlo y da click en el botón con el símbolo de "Bote de basura" |

##### Escenario Principal de Éxito
* 1. La aplicación muestra el formulario para seleccionar los perfiles a eliminar.
* 2. El usuario presiona con el símbolo de "Bote de basura".
* 3. El usuario presiona el botón "Guardar"
* 4. La aplicación enviá al servicio web la solicitud de eliminación de perfiles con la lista seleccionada.
* 5. El servicio web elimina los perfiles de la base de dato.
* 6. El servicio web responde con un mensaje de confirmación de la solicitud.
* 7. La aplicación actualiza la lista de perfiles.
* 8. La aplicación regresa a la pantalla de perfiles. El caso de uso termina.

##### Extensiones
* 1.1 El usuario da click en el botón de atrás.
	* 1.1.1 La aplicación regresa a la pantalla de perfiles.
* 2.1 La aplicación no logra establecer conexión con el servicio web.
	* 2.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 3.1 El servicio web no asienta las modificaciones.
	* 3.1.1 El servicio web responde a la aplicación con el error encontrado.
	* 3.1.2 La aplicación notifica al usuario el error.

***
| Identificador | FONDA_CU_FO_1_7 |
|-------------:|:------------|
| **Caso de uso** | Listar los perfiles de la cuenta de usuario |
| **Precondición** | Sesión de usuario iniciada |
| **Condición final de éxito** |Lista los perfiles de la cuenta de usuario |
| **Condición Final de Fallo** |No se listan los perfiles de la cuenta de usuario |
| **Actor(es) Primario(s)** | Usuario  |
| **Disparador** | El usuario presiona la opción de perfiles en el menú principal |

##### Escenario Principal de Éxito
* 1. La aplicación muestra el formulario para seleccionar los perfiles a eliminar.
* 2. El usuario presiona con el símbolo de "Bote de basura".
* 3. El usuario presiona el botón "Guardar"
* 4. La aplicación enviá al servicio web la solicitud de eliminación de perfiles con la lista seleccionada.
* 5. El servicio web elimina los perfiles de la base de dato.
* 6. El servicio web responde con un mensaje de confirmación de la solicitud.
* 7. La aplicación actualiza la lista de perfiles.
* 8. La aplicación regresa a la pantalla de perfiles. El caso de uso termina.

##### Extensiones
* 1.1 El usuario da click en el botón de atrás.
	* 1.1.1 La aplicación regresa a la pantalla de perfiles.
* 2.1 La aplicación no logra establecer conexión con el servicio web.
	* 2.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 3.1 El servicio web no asienta las modificaciones.
	* 3.1.1 El servicio web responde a la aplicación con el error encontrado.
	* 3.1.2 La aplicación notifica al usuario el error.

	***
| Identificador | FONDA_CU_FO_1_8|
|-------------:|:------------|
| **Caso de uso** | Recuperación de contraseña |
| **Precondición** | La aplicación móvil no debe tener asociada una cuenta de usuario |
| **Condición final de éxito** | Cambio de contraseña |
| **Condición Final de Fallo** | No se realiza el cambio de contraseña
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario selecciona la opción de recuperar contraseña |

##### Escenario Principal de Éxito
* 1. La aplicación enviá al servicio web la solicitud de recuperación de contraseña
* 2. El servicio web valida el correo asociado a la solicitud.
* 3. El servicio web enviá una contraseña generada al correo del usuario.
* 4. El servicio web responde a la aplicación con un mensaje de envió al correo.
* 5. La aplicación muestra el mensaje al usuario. El caso de uso termina.

##### Extensiones
* 1.1 La aplicación no logra establecer conexión con el servicio web.
	* 1.1.1 La aplicación muestra un mensaje de notificación al usuario.
* 2.1 El servicio web no valida el correo.
	* 2.1.1 El servicio web responde a la aplicación con el error encontrado.
	* 2.1.2 La aplicación notifica al usuario el error.

	***

	
--------------------------------------------------------------------------------------------------------------------
|[3.1.4 BackOffice - Módulo 4](SRS-BO-Modulo-4)|[Índice](SRS-Index)|[3.1.6 FrontOffice - Módulo 2](SRS-FO-Modulo-2)|
|----------------------------------------------|-------------------|-----------------------------------------------|