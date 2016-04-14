|[3 Especificación de requerimientos](SRS-3-Especificacion-de-requerimientos)|[Índice](SRS-Index)|[3.1.2 BackOffice - Módulo 2](SRS-BO-Modulo-2)|
|----------------------------------------------------------------------------|-------------------|----------------------------------------------|
-------------------------------------------------------------------------------------------------------------------------------------------------

### 3.1.1 BackOffice - Módulo 1: Módulo de ingreso, gestión de usuarios y seguridad

#### 3.1.1.1 Propósito
Este módulo brindará  las  herramientas necesarias para realizar los registros de usuarios y permitirá mediante el rol asociado a dicho usuario con sus privilegios establecer las diversas operaciones a las cuales tendrá acceso una vez ingrese al sistema.
#### 3.1.1.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | El Sistema deberá permitir el registro de un nuevo usuario. | Alta |
| FONDA_RF_BO_1_2 | El sistema deberá permitir el inicio de sesión del usuario. | Alta |
| FONDA_RF_BO_1_3 | El sistema deberá permitir cerrar la sesión al usuario. | Media |
| FONDA_RF_BO_1_4 | El sistema deberá permitir la consulta de usuarios registrados. | Alta |
| FONDA_RF_BO_1_5 | El Sistema deberá permitir la modificación de los datos de un usuario | Alta |
| FONDA_RF_BO_1_6 | El Sistema deberá permitir la desactivación de un usuario. | Media |
| FONDA_RF_BO_1_7 | El sistema deberá permitir al usuario restablecer la contraseña. | Media |
| FONDA_RF_BO_1_8 | El Sistema deberá permitir la activación de un usuario. | Media |
| FONDA_RF_BO_1_9 | El sistema deberá permitir crear un nuevo rol. | Baja |
| FONDA_RF_BO_1_10 | El sistema deberá permitir a los administradores modificar (agregar y eliminar) los privilegio de un usuario. | Alta |
| FONDA_RF_BO_1_11 | El sistema deberá permitir el despliegue de las opciones del menú de acuerdo al rol del usuario. | Alta |
| FONDA_RF_BO_1_12 | El sistema deberá permitir a los administradores consultar la lista de los roles registrados.| Alta |
| FONDA_RF_BO_1_13 | El sistema deberá permitir el cambio de rol. | Alta |
| FONDA_RF_BO_1_14 | El  sistema deberá permitir el cambio de Status de un rol. | Media |
| FONDA_RF_BO_1_15 | El sistema deberá permitir crear un privilegio nuevo. | Media |
| FONDA_RF_BO_1_16 | El sistema deberá permitir consultar los privilegios existentes. | Alta |
| FONDA_RF_BO_1_17 | El sistema deberá permitir modificar un privilegio. | Media |

#### 3.1.1.3 Casos de uso

| Identificador | FONDA_CU_BO_1_1 |
|-------------:|:------------|
| Caso de uso | Registrar Nuevo Usuario. |
| **Precondición** | Conexión de red.<br> Existencia del rol de administrador de sistema.<br> Haber iniciado como administrador de sistema. |
| **Condición final de éxito** | Confirmación exitosa de registro de usuario. |
| **Condición final de fallo** | Error en el registro de usuario. |
| **Actor(es) Primario(s)** | Administrador de Sistema. |
| Disparador | El actor ingresa a la página principal (panel de control). |

##### Escenario Principal de Éxito 
* 1. El actor busca y presiona en el panel del menú (panel de control) la sección de registrar nuevos usuarios o cuentas.
* 2. El sistemas presenta la interfaz con el formulario y los datos necesarios (nombre, apellido, correo, dirección, id, contraseña, entre otros)
* 3. El actor ingresa los datos solicitados en el formulario
* 4. El actor presiona el botón de finalizar (Aceptar o enviar)
* 5. El sistema verifica la información suministrada en el formulario, realizando todas las validaciones correspondientes
* 6. El sistema devuelve un mensaje de registro exitoso. 
* 7. El sistema regresa a la página principal del panel de control. El Caso de uso termina.

##### Extensiones
* 4.1. El actor no ingresa todos los campos obligatorios del formulario.
 * 4.1.1. El sistema genera un mensaje indicando que debe llenar los campos obligatorios. El caso  de uso termina.
* 4.2. El actor ingresa de manera errónea (formato, incompleto) algún campo del formulario
 * 4.2.1. El sistema genera un mensaje indicando el error en el o los campos. El caso  de uso termina.
* 6.1. El sistema no realiza el registro, devolviendo un mensaje indicando el error. Se mantiene en la misma interfaz. El caso de uso termina


***
| Identificador | FONDA_CU_BO_1_2 |
|-------------:|:------------|
| Caso de uso | Inicio de Sesión. |
| **Precondición** | Conexión de red.<br> Ingresar a la página de inicio del sistema. |
| **Condición final de éxito** | El actor ingresará exitosamente. |
| **Condición final de fallo** | Error, el actor no podrá ingresar. |
| **Actor(es) Primario(s)** | Usuario |
| Disparador | El actor ingresa a la página e ingresa sus datos intentando iniciar sesión. |

##### Escenario Principal de Éxito 
* 1. El actor ingresa cédula y contraseña.
* 2. El actor le da click al inicio de sesión.
* 3. El sistema valida que los datos suministrados sean correctos permitiendo el ingreso. 
* 4. EL sistema muestra la interfaz correspondiente según el rol. El Caso de uso termina.

##### Extensiones
* 2.1 El actor no llena los campos solicitados.
 * 2.1.1 El sistema muestra un mensaje de error solicitando completar los campos necesarios.
* 3.1 El actor introduce un numero de cedula y/o contraseña inválidos.
 * 3.1.2 .El sistema muestra un mensaje de error  indicando que la cedula y/o la contraseña no son correctos.


***
| Identificador | FONDA_CU_BO_1_3 |
|-------------:|:------------|
| Caso de uso | Cerrar Sesión. |
| **Precondición** | Conexión de red.<br> El actor inició sesión exitosamente.  |
| **Condición final de éxito** | El actor cierra exitosamente su sesión.|
| **Condición final de fallo** | Error, el actor no podrá cerrar sesión. 
| **Actor(es) Primario(s)** | Usuario. |
| Disparador | El actor da click al botón cerrar sesión. |

##### Escenario Principal de Éxito 
* 1. El actor hace click en el botón cerrar sesión.
* 2. El sistema redirecciona al actor a la ventana de inicio de sesiión. El Caso de uso termina.

##### Extensiones
* 1.1 El sistema no pudo cerrar sesión.
 * 1.1.1 El sistema muestra un mensaje de error al no poder cerrar la sesión.


***
| Identificador | FONDA_CU_BO_1_4 |
|-------------:|:------------|
| Caso de uso | Consultar Cuenta de Usuario. |
| **Precondición** | Conexión de red.<br> Rol de administrador debe existir en el sistema.<br> Haber iniciado sesión como administrador. |
| **Condición final de éxito** | Consulta de datos satisfactoria. |
| **Condición final de fallo** | Error en la consulta de los datos. |
| **Actor(es) Primario(s)** | Administrador de Sistema. |
| Disparador | El actor ingresa a la página principal. |

##### Escenario Principal de Éxito 
* 1. El actor busca y presiona en el panel del menú (panel de control) la sección consulta de usuarios o cuentas.
* 2. El sistema presenta la interfaz con la lista o tabla de usuarios registrados.
* 3. El usuario selecciona el usuario que desea consultar.
* 4. El sistema presenta la interfaz con la información disponible del usuario seleccionado. El caso de uso termina.

##### Extensiones
* 4.1. El sistema no puede mostrar la información.
 * 4.1.1. El sistema muestra un mensaje o notificación indicando que hubo un error al cargar la información. El caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_5 |
|-------------:|:------------|
| Caso de uso | Modificar Cuenta de Usuario. |
| **Precondición** | Conexión de red.<br> Rol de administrador debe existir en el sistema.<br> Haber iniciado sesión como administrador. |
| **Condición final de éxito** | Confirmación exitosa de modificación de datos. |
| **Condición final de fallo** | Error en alguna modificación de datos. |
| **Actor(es) Primario(s)** | Administrador de Sistema. |
| Disparador | El actor ingresa a la página principal. |

##### Escenario Principal de Éxito 
* 1. El actor busca y presiona en el panel del menú (panel de control) la sección de modificar usuarios o cuentas.
* 2. El sistema presenta la interfaz con el formulario y los datos disponibles para la modificación (nombre, apellido, correo, dirección, id, etc).
* 3. El actor ingresa o cambia los datos que desea actualizar en el formulario.
* 4. El actor presiona el botón de finalizar (Aceptar o enviar).
* 5. El sistema verifica la información suministrada en el formulario, realizando todas las validaciones correspondientes.
* 6. El sistema realiza los cambios y devuelve un mensaje de actualización exitosa. 
* 7. El sistema regresa a la  interfaz del panel  de control. El Caso de uso termina.

##### Extensiones
* 4.1. El actor cambia y no completa todos o algunos de los campos obligatorios del formulario.
 * 4.1.1 El sistema genera un mensaje indicando que debe llenar los campos obligatorios. El caso  de uso termina.
* 4.2 El actor cambia de manera errónea (formato, incompleto) algún campo del formulario.
 * 4.2.1 El sistema genera un mensaje indicando el error en el o los campos. El caso  de uso termina.
* 6.1 El sistema no realiza los cambios y devuelve un mensaje indicando el error que se presentó. El sistema se mantiene en la interfaz. El caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_6 |
|-------------:|:------------|
| Caso de uso | Desactivar Cuenta de Usuario. |
| **Precondición** | Conexión de red.<br> Rol de administrador debe existir en el sistema.<br> Haber iniciado sesión como administrador.<br> El usuario o cuenta debe existir y su status debe estar Activo. |
| **Condición final de éxito** | Confirmación de desactivación de cuenta de usuario realizada. |
| **Condición final de fallo** | Error, desactivación de cuenta de usuario no realizada. |
| **Actor(es) Primario(s)** | Administrador de Sistema. |
| Disparador | El actor ingresa a la página principal. |

##### Escenario Principal de Éxito 
* 1. El actor busca y presiona en el panel del menú (panel de control) la sección de consultar usuarios o cuentas.
* 2. El actor busca el usuario  o cuenta que desea desactivar.
* 3. El actor busca dentro de la información del usuario el botón o casilla correspondiente al “Status”.
* 4. El actor presiona el botón o casilla, cambiando su estado a “Inactivo”.
* 5. El actor presiona el botón “Guardar Cambios”.
* 6. El sistema muestra una notificación indicando que la modificación fue exitosa.
* 7. El sistema regresa a la interfaz de la consulta de usuarios. El caso de uso termina.

##### Extensiones
* 5.1. El sistema no realiza el cambio por algún error.
 * 5.1.1 El sistema muestra un mensaje o notificación indicando el error que se generó. El caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_7 |
|-------------:|:------------|
| Caso de uso | Restablecer contraseña. |
| **Precondición** | Conexión de red.<br> Rol de administrador debe existir en el sistema.<br> Ingresar en la página de inicio de sesión del sistema. |
| **Condición final de éxito** | Restablecimiento de contraseña de manera exitosa. |
| **Condición final de fallo** | Error al restablecer la contraseña. |
| **Actor(es) Primario(s)** | Usuario. |
| Disparador | El actor presiona el enlace “¿Olvidó su contraseña?” que se encuentra en la página de inicio de sesión. |

##### Escenario Principal de Éxito 
* 1. El sistema muestra interfaz con un formulario donde se solicita el correo electrónico.
* 2. El actor ingresa dirección  de correo electrónico
* 3. El sistema procede a validar el correo y su usuario.
* 4. El sistema envía a la dirección de correo,  un link para redirigir al restablecimiento de la contraseña.
* 5. El actor recibe el correo e ingresa al link enviado por el sistema.
* 6. El sistema direcciona a una interfaz con un formulario donde se solicita la nueva  contraseña y la repetición de la misma.
* 7. El actor introduce la nueva contraseña (dos veces).
* 8. El sistema verifica las validaciones correspondientes (coincidencia, formato).
* 9. El sistema registra la nueva contraseña y la asocia al usuario correspondiente.
* 10. El sistema devuelve un mensaje indicando el cambio de contraseña realizado  con éxito. El caso de uso termina.

##### Extensiones
* 2.1. El actor ingresa de manera errónea el correo electrónico en formulario.
* 4.1.1 El sistema genera un mensaje indicando el error. El caso  de uso termina.
* 3.1 El sistema no logra validar el correo indicado ni su usuario.
 * 3.1.1 El sistema devuelve un mensaje indicando el error. El caso de uso termina.
* 5.1 El actor no recibe el correo. 
 * 5.1.1 El actor debe dirigirse de nuevo a la interfaz de inicio de sesión y repetir los pasos. El caso de uso termina.
* 8.1 La contraseña introducida no cumple con el formato correspondiente o no coinciden.
 * 8.1.1 El sistema indica mediante un mensaje o notificación el error de formato que se produjo. El caso de uso termina.
* 9.1 El sistema no puede registrar la contraseña (asociación, conexión base de datos, etc).
 * 9.1.1 El sistema devuelve un mensaje indicando el error. El caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_8 |
|-------------:|:------------|
| Caso de uso | Activar Cuenta de Usuario. |
| **Precondición** | Conexión de red.<br> Rol de administrador debe existir en el sistema.<br> Haber iniciado sesión como administrador.<br> El usuario o cuenta debe existir y su status debe estar Inactivo. |
| **Condición final de éxito** | Confirmación de Activación de cuenta de usuario realizada. |
| **Condición final de fallo** | Error, Activación de cuenta de usuario no realizada. |
| **Actor(es) Primario(s)** | Administrador de Sistema. |
| Disparador | El actor ingresa a la página principal. |

##### Escenario Principal de Éxito 
* 1. El actor busca y presiona en el panel del menú (panel de control) la sección de consultar usuarios o cuentas.
* 2. El actor busca el usuario  o cuenta que desea activar.
* 3. El actor busca dentro de la información del usuario el botón o casilla correspondiente al “Status”.
* 4. El actor presiona el botón o casilla, cambiando su estado a “Activo”.
* 5. El actor presiona el botón “Guardar Cambios”
* 6. El sistema muestra una notificación indicando que la modificación fue exitosa.
* 7. El sistema regresa a la interfaz de la consulta de usuarios. El caso de uso termina.

##### Extensiones
* 5.1. El sistema no realiza el cambio por algún error.
 * 5.1.1. El sistema muestra un mensaje o notificación indicando el error que se generó. El caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_9 |
|-------------:|:------------|
| **Caso de uso** | Crear un rol. |
| **Precondición** | Conexión de red.<br> El actor inició sesión exitosamente. <br> El actor debe tener rol de administrador. |
| **Condición final de éxito** | El actor creó exitosamente el rol. |
| **Condición final de fallo** | El actor no consigue crear un rol.	
| **Actor(es) Primario(s)** | Usuario. |
| **Disparador** | El actor le da click a crear nuevo rol. |

##### Escenario Principal de Éxito
* 1. El sistema despliega la interfaz de creación de rol (Nombre, Descripción).
* 2. El actor introduce los datos para crear rol.
* 3. El actor presiona aceptar.
* 4. El sistema muestra un mensaje indicando que el rol se creó exitosamente, El Caso de uso termina.

##### Extensiones
* 3.1 El actor no ingresa los campos solicitados.
 * 3.1.1 El sistema muestra un mensaje  solicitando completar los campos necesarios.


***
| Identificador | FONDA_CU_BO_1_10 |
|-------------:|:------------|
| **Caso de uso** | Modificar privilegios a un usuario. |
| **Precondición** | Conexión de red.<br> El actor inició sesión exitosamente.<br> El actor debe tener rol de administrador. |
| **Condición final de éxito** | Es agregado o eliminar el privilegio exitosamente. |
| **Condición final de fallo** | No se pudo agregar o eliminar privilegio. |
| **Actor(es) Primario(s)** | Administrador.|
| **Disparador** | El actor le da click a modificar privilegio. |

##### Escenario Principal de Éxito
* 1. El actor selecciona modificar privilegio a un usuario.
* 2. El sistema despliega 2 listas.
* 3. El actor agrega o elimina privilegios.
* 4. El actor acepta los cambios. El caso de uso termina.

##### Extensiones
* 3.1 El sistema no permite agregar  ya que posee todos los privilegios.
 * 3.1.1 El actor presiona cancelar. El caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_11 |
|-------------:|:------------|
| Caso de uso | Desplegar Menú|
| **Precondición** | Conexión de red .<br> Iniciar sesión. |
| **Condición final de éxito** | El sistema muestra el menú de opciones con éxito. |
| **Condición final de fallo** | Error, el sistema no puede mostrar el menú de opciones. |
| **Actor(es) Primario(s)** | Administrador. |
| Disparador | El actor ingresa con éxito al sistema. |

##### Escenario Principal de Éxito 
* 1. El sistema verifica el rol del usuario logueado y obtiene todos los privilegios del mismo.
* 2. El sistema valida los privilegios y opciones del usuario.
* 3. El sistema muestra el menú de opciones con éxito. El Caso de uso termina.

##### Extensiones
* 3.1  El sistema no muestra el menú de opciones con éxito y en su lugar muestra un mensaje de error. El Caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_12 |
|-------------:|:------------|
| Caso de uso | Listar roles y privilegios. |
| **Precondición** | Conexión de red.<br> El actor inició sesión exitosamente.<br> El actor debe tener rol de administrador. |
| **Condición final de éxito** | El actor puede ver la lista de usuarios con su rol y sus privilegios. |
| **Condición final de fallo** | El sistema por error no permite visualizar la lista de usuarios. |
| **Actor(es) Primario(s)** | Usuario. |
| Disparador | El actor ingresa a la página. |

##### Escenario Principal de Éxito 
* 1. El actor da click al botón de listar usuarios.
* 2. El sistema muestra en pantalla la lista de usuarios con sus respectivo rol y privilegio.

##### Extensiones
* 1.1 El Sistema no pudo mostrar la lista de usuarios.
 * 1.1.1 El sistema muestra un mensaje de error al no poder mostrar lista de usuarios.


***
| Identificador | FONDA_CU_BO_1_13 |
|-------------:|:------------|
| Caso de uso | Cambiar rol de Usuario. |
| **Precondición** | Conexión de red.<br> El actor logueado debe tener rol de administrador. |
| **Condición final de éxito** | Se ha realizado el cambio con éxito. |
| **Condición final de fallo** | Error, el cambio no se pudo realizar. |
| **Actor(es) Primario(s)** | Administrador. |
| Disparador | El actor da click a modificar rol. |

##### Escenario Principal de Éxito 
* 1. El actor selecciona el usurio al que desea cambiarle el rol.
* 2. El sistema busca y muestra el rol actual del usuario y la lista de roles disponibles.
* 3. El actor selecciona el rol a asignar.
* 4. El actor da click a modificar.
* 5. El sistema guarda los cambios y muestra un mensaje de éxito. El Caso de uso termina.

##### Extensiones
* 5.1 El sistema no puede guardar los cambios y muestra un mensaje de error. El Caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_14 |
|-------------:|:------------|
| Caso de uso | Cambiar Status del Rol. |
| **Precondición** | Conexión de red.<br> El actor logueado debe tener rol de administrador |
| **Condición final de éxito** | El rol se ha eliminado con éxito. |
| **Condición final de fallo** | Error, el rol no pudo ser eliminado. |
| **Actor(es) Primario(s)** | Administrador. |
| Disparador | El actor da click al botón eliminar. |

##### Escenario Principal de Éxito 
* 1. EL sistema valida el rol que desea eliminar.
* 2. El sistema elimina el rol y muestra un mensaje de éxito. El Caso de uso termina.

##### Extensiones
* 2.1 El sistema no logró eliminar el rol y muestra un mensaje Error. El Caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_15 |
|-------------:|:------------|
| Caso de uso | Crear Privilegio. |
| **Precondición** | Conexión de red.<br> El actor logueado debe tener rol de administrador |
| **Condición final de éxito** | Se ha creado el privilegio con éxito. |
| **Condición final de fallo** | Error, no se pudo crear el privilegio. |
| **Actor(es) Primario(s)** | Administrador. |
| Disparador | El actor selecciona crear privilegio |

##### Escenario Principal de Éxito 
* 1. El sistema solicita los datos del nuevo privilegio.
* 2. El actor ingresa la información solicitada.
* 3. El sistema valida los campos.
* 4. El sistema crea el nuevo privilegio y muestra un mensaje de éxito. El Caso de uso termina.

##### Extensiones
* 3.1 El sistema muestra un mensaje si los campos no son correctos.
* 4.1 El sistema no puede crea el nuevo privilegio y muestra un mensaje de error. El Caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_16 |
|-------------:|:------------|
| Caso de uso | Listar privilegios. |
| **Precondición** | Conexión de red.<br> El actor logeado debe tener rol de administrador. |
| **Condición final de éxito** | Se listan los privilegios con éxito. |
| **Condición final de fallo** | Error, no se logró listar los privilegios. |
| **Actor(es) Primario(s)** | Administrador. |
| Disparador | El actor selecciona listar privilegios. |

##### Escenario Principal de Éxito 
* 1. El sistema busca los privilegios en la base de datos.
* 2. El sistema lista los privilegios. El Caso de uso termina.

##### Extensiones
* 2.1 El sistema no lista los privilegios y muestra un mensaje de error. El Caso de uso termina.


***
| Identificador | FONDA_CU_BO_1_17 |
|-------------:|:------------|
| Caso de uso | Modificar un privilegio. |
| **Precondición** | Conexión de red.<br> El actor logeado debe tener rol de administrador. |
| **Condición final de éxito** | Se modifica el privilegio con éxito. |
| **Condición final de fallo** | Error, el sistema no pudo modificar privilegios. |
| **Actor(es) Primario(s)** | Administrador. |
| Disparador | El actor selecciona modificar privilegio. |

##### Escenario Principal de Éxito 
* 1. El sistema muestra la información actual del privilegio.
* 2. El actor modifica los datos deseados y da click a modificar.
* 3. El sistema valida los campos.
* 4. El sistema guarda los cambios y muestra un mensaje de éxito. El Caso de uso termina.

##### Extensiones
* 3.1 El sistema muestra un mensaje si los campos no son correctos.
* 4. El sistema no guarda los cambios y muestra un mensaje de error. El Caso de uso termina.


-------------------------------------------------------------------------------------------------------------------------------------------------
|[3 Especificación de requerimientos](SRS-3-Especificacion-de-requerimientos)|[Índice](SRS-Index)|[3.1.2 BackOffice - Módulo 2](SRS-BO-Modulo-2)|
|----------------------------------------------------------------------------|-------------------|----------------------------------------------|
