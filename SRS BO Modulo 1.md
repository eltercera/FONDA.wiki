|[3 Especificación de requerimientos](SRS-3-Especificacion-de-requerimientos)|[Índice](SRS-Index)|[3.1.2 BackOffice - Módulo 2](SRS-BO-Modulo-2)|
|----------------------------------------------------------------------------|-------------------|----------------------------------------------|
-------------------------------------------------------------------------------------------------------------------------------------------------

### 3.1.1 BackOffice - Módulo 1: Módulo de ingreso, gestión de usuarios y seguridad

#### 3.1.1.1 Propósito
Este módulo brindará  las  herramientas necesarias para realizar los registros de usuarios y permitirá mediante el rol asociado a dicho usuario con sus privilegios establecer las diversas operaciones a las cuales tendrá acceso una vez ingrese al sistema.
#### 3.1.1.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | El sistema deberá permitir el ingreso del usuario. | Alta |
| FONDA_RF_BO_1_2 | El sistema deberá verificar al usuario para que este pueda ingresar al sistema. | Alta |
| FONDA_RF_BO_1_3 | El Sistema deberá permitir el registro de un nuevo usuario. | Alta |
| FONDA_RF_BO_1_4 | El Sistema deberá permitir la modificación de los datos de un usuario. | Media |
| FONDA_RF_BO_1_5 | El Sistema deberá permitir el cambio de status de un usuario. | Media |
| FONDA_RF_BO_1_6 | El sistema deberá permitir cerrar la sesión al usuario. | Alta |
| FONDA_RF_BO_1_7 | El sistema deberá permitir crear un nuevo rol. | Media |
| FONDA_RF_BO_1_8 | El sistema deberá permitir el despliegue de las opciones del menú de acuerdo al rol del usuario. | Alta |
| FONDA_RF_BO_1_9 | El sistema deberá permitir a los administradores poder mostrar el rol  asociado y los privilegios de los usuarios. | Alta |
| FONDA_RF_BO_1_10 | El sistema deberá permitir el cambio de rol  y privilegios. | Alta |
| FONDA_RF_BO_1_11 | El sistema deberá permitir a los administradores poder agregar un nuevo privilegio a un usuario. | Alta |
| FONDA_RF_BO_1_12 | El sistema deberá permitir a los administradores poder eliminar un privilegio a un rol.| Alta |
| FONDA_RF_BO_1_13 | El sistema deberá permitir al usuario restablecer una contraseña olvidada. | Media |
| FONDA_RF_BO_1_14 | El sistema deberá enviar un correo a la cuenta de usuario registrada para el restablecimiento de la contraseña. | Media |


#### 3.1.1.3 Casos de uso

| Identificador | FONDA_CU_BO_1_2 |
|-------------:|:------------|
| Caso de uso | Inicio de Sesión |
| **Precondición** | Conexión de red.<br> Ingresar a la página de inicio del sistema. |
| **Condición final de éxito** | El usuario Ingresara exitosamente. |
| **Condición Final de Fallo** | Error, el usuario no podrá ingresar. |
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El usuario ingresa a la página e ingresa sus datos intentando iniciar sesión. |

##### Escenario Principal de Éxito 
* 1. El usuario ingresa cedula y contraseña.
* 2. El usuario le da click al inicio de sesión.
* 3. El sistema valida que los datos suministrados sean correctos permitiendo el ingreso. 
* 4. EL sistema muestra la interfaz correspondiente según el rol. El Caso de uso termina.

##### Extensiones
* 2.1 El usuario no llena los campos solicitados.
 * 2.1.1 El sistema muestra un mensaje de error solicitando completar los campos necesarios.
* 3.1 El usuario introduce un numero de cedula y/o contraseña inválidos.
 * 3.1.2 .El sistema muestra un mensaje de error  indicando que la cedula y/o la contraseña no son correctos.

***
| Identificador | FONDA_CU_BO_1_3 |
|-------------:|:------------|
| Caso de uso | Cerrar Sesión |
| **Precondición** | Conexión de red.<br> El usuario  inicio sesión exitosamente.  |
| **Condición final de éxito** | El usuario Cierra  exitosamente  su sesión.|
| **Condición Final de Fallo** | Error, el usuario no podrá cerrar sesión. 
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El usuario da click al botón cerrar sesión. |

##### Escenario Principal de Éxito 
* 1. El usuario  hace click en el botón cerrar sección.
* 2. El sistema redirección al usuario a la ventana de inicio de sección. El Caso de uso termina.


##### Extensiones
* 1.1 El Sistema no pudo cerrar sección.
 * 1.1.1 El sistema muestra un mensaje de error al no poder cerrar la sección.

 ***
| Identificador | FONDA_CU_BO_1_7 |
|-------------:|:------------|
| **Caso de uso** | Crear un rol  |
| **Precondición** | Conexión de red.<br> El usuario  inicio sesión exitosamente. <br> El usuario debe tener rol de administrador.  |
| **Condición final de éxito** | El usuario creo exitosamente el rol.  |
| **Condición Final de Fallo** | El usuario no consigue crear un rol.	
| **Actor(es) Primario(s)** | Usuario |
| **Disparador** | El usuario le da click a crear nuevo rol. |

##### Escenario Principal de Éxito
* 1. El sistema despliega la interfaz de creación de rol (Nombre, Descripción).
* 2. El usuario introduce los datos para crear rol.
* 3. El usuario presiona aceptar.
* 4. El sistema muestra un mensaje indicando que el rol se creó exitosamente, El Caso de uso termina.

##### Extensiones
* 3.1 El usuario no ingresa los campos solicitados.
 * 3.1.1 El sistema muestra un mensaje  solicitando completar los campos necesarios.

***
| Identificador | FONDA_CU_BO_1_8 |
|-------------:|:------------|
| **Caso de uso** | Agregar privilegio a un usuario.|
| **Precondición** | Conexión de red.<br> El usuario  inicio sesión exitosamente.<br> El usuario debe tener rol de administrador.  |
| **Condición final de éxito** | Es agregado el privilegio exitosamente. |
| **Condición Final de Fallo** | No se pudo agregar privilegio. 	
| **Actor(es) Primario(s)** |  Usuario  |
| **Disparador** | El administrador le da click agregar privilegio.  |

##### Escenario Principal de Éxito
* 1. El  administrador selecciona  agregar privilegio en un usuario .
* 2. el sistema despliega la lista de privilegios.
* 3. El administrador escoge un privilegio.
* 4. El administrado presiona agregar.


##### Extensiones
* 2.1 El sistema despliega lista vacía ya que posee todos los privilegios.
 * 2.1.1 El usuario presiona cancelar, el caso de uso termina. 


***
| Identificador | FONDA_CU_BO_1_10 |
|-------------:|:------------|
| Caso de uso | Listar roles y privilegios del Usuario. |
| **Precondición** | Conexión de red.<br> El usuario  inicio sesión exitosamente.<br> El usuario debe tener rol de administrador.  |
| **Condición final de éxito** | El usuario puede ver la lista de usuarios con su rol y sus privilegios.  |
| **Condición Final de Fallo** |  El sistema por error no permite visualizar la lista de usuarios. 
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El usuario ingresa a la página. |

##### Escenario Principal de Éxito 
* 1. El usuario da click al botón de listar usuarios.
* 2. El sistema  muestra la pantalla con la lista de usuarios con sus respectivo rol y privilegio.


##### Extensiones
* 1.1 El Sistema no pudo mostrar la lista de usuarios.
 * 1.1.1 El sistema muestra un mensaje de error al no poder mostrar lista de usuarios.

 ***
| Identificador | FONDA_CU_BO_1_X |
|-------------:|:------------|
| **Caso de uso** | Nombre el caso de uso X |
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

-------------------------------------------------------------------------------------------------------------------------------------------------
|[3 Especificación de requerimientos](SRS-3-Especificacion-de-requerimientos)|[Índice](SRS-Index)|[3.1.2 BackOffice - Módulo 2](SRS-BO-Modulo-2)|
|----------------------------------------------------------------------------|-------------------|----------------------------------------------|
