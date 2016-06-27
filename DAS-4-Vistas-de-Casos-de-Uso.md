|[3 Objetivos y Limitaciones de la Arquitectura](DAS\ 3\ Objetivos\ y\ Limitaciones\ de\ la\ Arquitectura)|[Índice](DAS\ Index)|[5 Esquema Lógico](DAS\ 5\ Esquema\ Logico)|
|----------|-----------------------|------------------------------------|
------------------------------------------------------------------------

# 4 Vistas de Casos de Uso

El sistema FONDA consta de una serie de funcionalidades agrupadas por módulos según los componentes que lo conforman. El BackOffice, que se encarga de la gestión de restaurante contiene las funcionalidades para el manejo y control de: empleados, mesas, ubicación, menú, administración, entre otros servicios del restaurante. Mientras que el FrontOffice, maneja la búsqueda de restaurante, reservación de mesa y elaboración de ordenes, que el comensal pueda solicitar de manera remota, por medio de un dispositivo telefónico Android.

#### 4.1 BackOffice - Módulo 1: Módulo de ingreso, gestión de usuarios y seguridad

 Este módulo brindará  las  herramientas necesarias para realizar la gestión  de usuarios y permitirá mediante el rol asociado a dicho usuario  diferentes operaciones a las cuales tendrá acceso una vez ingrese al sistema.

![Caso de Uso - Gestion de Usuarios BO](images/DCU_BO_RF_1_1.png)

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | Registrar Uuario: Permite registrar un usuario en el sistema]. . | Si tiene impacto en la arquitectura dado que se crea un usuario con un rol que podra interactuar con el sistema.||
| FONDA_RF_BO_1_2 | Iniciar sesión: Permite ingresar a un usuario al sistema. | No tiene impacto en la arquitectura|
| FONDA_RF_BO_1_3 | Cerrar sesión: Permite al usuario que esta en el sistema cerrar su sesion. |No tiene impacto en la arquitectura |
| FONDA_RF_BO_1_4 | Consultar Usuarios: El sistema debera permitir  consultar los usuarios  del sistema . | No tiene impacto en la arquitectura|
| FONDA_RF_BO_1_5 | Modificar Usuario: El sistema debera permitir  la modificacion de usuario.| No tiene impacto en la arquitectura|
| FONDA_RF_BO_1_6 | Desactivar Usuario: EL sistema debera permirir la dactivacion de usuarios. |No tiene impacto en la arquitectura|
| FONDA_RF_BO_1_7 | Restablecer Contraseña: El sistema permite el restablecimeitno de la contraseña. |No tiene impacto en la arquitectura|
| FONDA_RF_BO_1_8 | Activar usuario: El sistema debera permitir la activacion de un usuario. |No tiene impacto en la arquitectura|

#### 4.2 BackOffice - Módulo 2: Módulo para la gestión de restaurantes, número comensales, mesas y geoposición

El Módulo 2, está destinado a la gestión de restaurantes, permitiendo consultar, agregar, modificar, activar o desactivar restaurantes, también se encargará de la gestión de mesas, se podrá consultar, agregar, modificar y activar o desactivar mesas. Se manejará el número de comensales en el restaurante y su geoposición. Éste módulo será usado por un usuario administrador dentro del restaurante.

![Caso de Uso - Gestion de Mesas](images/DCU_BO_2_1.png)
![Caso de Uso - Gestion de Restaurantes](images/DCU_BO_2_3.png)
![Caso de Uso - Geoposición](images/DCU_BO_2_2.png)

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_2_1 | El sistema deberá permitir agregar nuevos restaurantes. | Si tiene impacto en la arquitectura debido a que crea un nuevo Restaurante el cual estará asociado los procesos del sistema de FrontOffice y BackOffice |
| FONDA_RF_BO_2_2 | El sistema deberá permitir actualizar los datos de los restaurantes registrados.| Si tiene impacto en la arquitectura debido a que edita Restaurantes que estarán asociados los procesos del sistema de FrontOffice y BackOffice|
| FONDA_RF_BO_2_3 | El sistema deberá permitir activar restaurantes registrados. | No tiene impacto en la arquitectura |
| FONDA_RF_BO_2_4 | El sistema deberá permitir desactivar restaurantes registrados. | No tiene impacto en la arquitectura |
| FONDA_RF_BO_2_5 | El sistema deberá permitir agregar nuevas mesas en un restaurante. | Si tiene impacto en la arquitectura debido a que crea una nueva Mesa el cual estará asociado los procesos del sistema de FrontOffice y BackOffice|
| FONDA_RF_BO_2_6 | El sistema deberá permitir actualizar los datos de las mesas en los restaurantes registrados. | Si tiene impacto en la arquitectura debido a que edita Mesas que estarán asociados los procesos del sistema de FrontOffice y BackOffice |
| FONDA_RF_BO_2_7 | El sistema deberá permitir activar las mesas de un restaurante. | No tiene impacto en la arquitectura |
| FONDA_RF_BO_2_8 | El sistema deberá permitir desactivar las mesas de un restaurante. | No tiene impacto en la arquitectura|
| FONDA_RF_BO_2_9 | El sistema deberá consultar Restaurantes | No tiene impacto en la arquitectura |
| FONDA_RF_BO_2_10 | El sistema deberá detectar cuando un comensal llegue a un restaurante. | No tiene impacto en la arquitectura |
| FONDA_RF_BO_2_11 | El sistema deberá permitir consultar las mesas de un restaurante. | No tiene impacto en la arquitectura|

#### 4.3 BackOffice - Módulo 3: Módulo para la gestión de menú, recomendaciones y precios
  
  
  ![Caso de Uso - Registro y Autentificación](images/DCU_BO_3_1.png)

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_CU_BO_3_1 | El sistema deberá agregar una categoría al menú |  No tiene impacto en la arquitectura |
| FONDA_CU_BO_3_2 | El sistema deberá modificar la categoría al menú | No tiene impacto en la arquitectura|
| FONDA_CU_BO_3_3 | El sistema deberá listar las categorías del menú  | No tiene impacto en la arquitectura |

  ![Caso de Uso - Registro y Autentificación](images/DCU_BO_3_2.png)

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_CU_BO_3_1 | El sistema deberá agregar un plato  |  No tiene impacto en la arquitectura |
| FONDA_CU_BO_3_2 | El sistema deberá modificar un plato | No tiene impacto en la arquitectura|
| FONDA_CU_BO_3_3 | El sistema deberá listar platos | No tiene impacto en la arquitectura |
| FONDA_CU_BO_3_4 | El sistema deberá hacer sugerencia del día a un plato | No tiene impacto en la arquitectura |

#### 4.4 BackOffice - Módulo 4: Módulo para la gestión de caja
  
  Engloba las funcionalidades para el funcionamiento de la caja del restaurante.
  En la figura "Caso de Uso - Gestion de la caja" se muestran los procesos desarrollados en este modulo.


 ![Caso de Uso - Gestion de la caja](images/DCU_BO_4_1.png)

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_CU_BO_4_3 | Crear Orden: Crear una cuenta a un comensal | Si tiene impacto en la arquitectura debido a que crea la cuenta que sera pagada. |
| FONDA_CU_BO_4_9 | Crear Factura: Cierra la cuenta de un comensal y genera su factura respectiva | Si, tiene impacto ya que es la confirmacion de que se ha pagado una cuenta|
| FONDA_CU_BO_4_8 | Consultar Order: Consulta las cuentas de un restaurante | N tiene un impacto, su funcion es unicamente para verificar cuales ordenes estan activas o cuales fueron cerradas. Aunque puede modificar ordenes activas y cerralas a partir de la consulta |

#### 4.5 FrontOffice - Módulo 1: Módulo para el registro y autenticación de usuarios
  
Engloba las funcionalidades para el registro e ingreso de comensales a la aplicación. En la figura "Caso de Uso - Registro y Autentificación" se muestran los procesos de usuarios que serán desarrollados en este modulo.

![Caso de Uso - Registro y Autentificación](images/DCU_FO_1_1.png)


[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_CU_FO_1_1 | Registro de Cuenta de usuario: Permite al comensal crearse una cuenta para ingresar al sistema.| Si tiene impacto en la arquitectura debido a que crea la cuenta a la cual estaran asociados los procesos de reservacion y solicitud de ordenes del sistema de FrontOffice |
| FONDA_CU_FO_1_2 | Inicio de sesion de usuario: Verifica la cuenta de usuario y realiza el ingreso de un dispositivo al FrontOffice.| No tiene impacto en la arquitectura, solo permite el ingreso al FrontOffice|
| FONDA_CU_FO_1_3 | Confirmacion cuenta del usuario: Comprueba los datos ingresados para el inicio de sesión de una cuenta de usuario (correo y contraseña) con los datos asentados en la base de datos. | No tiene impacto en la arquitectura. |
| FONDA_CU_FO_1_4 | Modificacion de perfil de usuario: Cambio de la informacion asentada en la base de datos del perfil asociado a la cuenta de usuario |  No tiene impacto en la arquitectura|
| FONDA_CU_FO_1_5 | Agregar perfil a la cuenta de usuario: Crea un nuevo perfil y lo asocia a la cuenta de usuario|  No tiene impacto en la arquitectura |
| FONDA_CU_FO_1_6 | Eliminar perfil de la cuenta de usuario: Eliminar los perfiles seleccionados de la cuenta del usuario |No tiene impacto en la arquitectura|
| FONDA_CU_FO_1_7 |Listar los perfiles de la cuenta de usuario: Muestra los perfiles que tiene un usuario asociados a su cuenta |No tiene impacto en la arquitectura|
| FONDA_CU_FO_1_8 |Recuperación de contraseña: Realiza un cambio en la contraseña de la cuenta de usuario  |No tiene impacto en la arquitectura|

#### 4.6 FrontOffice - Módulo 2: Módulo para el registro de restaurantes favoritos
  
Engloba las funcionalidad para el registro de restaurantes favoritos. En la figura "Caso de Uso - Registro de Restaurantes Favoritos" se muestran
los procesos.

![Caso de Uso - Registro de Restaurantes Favoritos](images/DCU_FO_2_1.png)

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_CU_FO_2_1 | Agregar restaurante a la lista de restaurantes favoritos : permite al usuario agregar un restaurante a su lista de restaurantes favoritos | Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software |
| FONDA_CU_FO_2_2 |  Consultar informacion general de restaurante agregar : mostrar toda la informacion contenida en el sistema referente al restaurant |  Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software|
| FONDA_CU_FO_2_4 |  Dar click en estrella de favoritos para agregar. | Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software| 
| FONDA_CU_FO_2_5 |  Guardar datos en la base de datos | Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software| 
| FONDA_CU_FO_2_6 |  Eliminar restaurant de la lista de restaurantes favoritos | Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software| 
| FONDA_CU_FO_2_7 | Dar click en estrella de favoritos para eliminar | Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software|
| FONDA_CU_FO_2_8 |  Guardar datos en la base de datos | Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software|
| FONDA_CU_FO_2_9 | Consultar restaurantes de la lista de restaurante favoritos | Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software |
| FONDA_CU_FO_2_10 | Consultar datos de la base de datos  | Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software |
| FONDA_CU_FO_2_11 |  Consultar informacion general de restaurante : mostrar toda la informacion contenida en el sistema referente al restaurant |  Este caso no afecta la funcionalidad de otros requerimientos, por lo tanto no tiene impacto en la arquitectura del software|

#### 4.7 FrontOffice - Módulo 3: Módulo para la búsqueda de restaurantes
  
El desarrollo de este módulo tiene como finalidad de prestar al usuario una herramienta para la búsqueda de restaurantes y su información relevante con la ayuda de filtros.

![Caso de Uso - Restaurantes Favoritos](images/DCU_FO_3_2.png)

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_CU_FO_1_1 | Buscar restaurantes: Búsqueda de restaurantes paginada. | No afecta a la arquitectura del sofware como está planteada. Sin embargo se implementan nuevos patrones de diseño. |
| FONDA_CU_FO_1_2 |  Aplicar filtros a busqueda: Búsqueda de restaurantes por tipo de categoría y/o zona. | No afecta a la arquitectura del sofware como está planteada. Sin embargo se implementan nuevos patrones de diseño. |
| FONDA_CU_FO_1_3 |  Consultar restaurante: Obtener información de tipo de comida, bicación, zona y horario asociados al restaurante seleccionado. | No afecta a la arquitectura del sofware como está planteada. Sin embargo se implementan nuevos patrones de diseño. |

#### 4.8 FrontOffice - Módulo 4: Módulo de reserva de mesa y arribo al restaurante
  
![Caso de Uso - Reserva y arribo al restaurante](images/DCU_FO_4_1.png)
![Caso de Uso - Reserva BO](images/DCU_BO_4_1.png)

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_CU_FO_4_1 | Realizar Reserva: permite a un comensal seleccionar fecha, hora y número de comensales para saber si hay si hay disponibilidad en el restaurante elegido.  | Si tiene impacto ya que mediante la reservación se disparan otras funcionalidades del sistema|
| FONDA_CU_FO_4_2 | Consultar Reservas: permite consultar aquellas reservas realizadas por el comensal. | No tiene impacto en la arquitectura|
| FONDA_CU_FO_4_3 | Cancelar Reservas: permite al comensal cancelar aquellas reservas a las cuales no pretende asistir. |No tiene impacto en la arquitectura|
| FONDA_CU_FO_4_4 | Arribo al Restaurante: mediante el envió de las coordenadas de localización del comensal, permite saber que llego al restaurante |Si tiene impacto ya que mediante este proceso se dispara el proceso de realizar pedido|
| FONDA_CU_FO_4_5 | Realizar Pedido: seleciona los platos que consumira el comensal que hizo la reserva | Tiene impacto ya que mediante este pedido se efectua el proceso de facturacion y cobro.
#### 4.9 FrontOffice - Módulo 5: Módulo para la gestión y pago de órdenes
  
Engloba las funcionalidades para la gestion de pagos de una orden . En la figura "Caso de Uso - Gestion de pago de la orden" se muestran los procesos para cerrar la cuenta y realizar el pago de la misma

![Caso de Uso - Gestion de pago de la orden](images/DCU_FO_5_1.png)

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_FO_5_1 | El sistema deberá mostrar el monto total y el detalle de las ordenes por mesa |  No tiene impacto en la arquitectura|
| FONDA_RF_FO_5_2 | El sistema deberá manejar el registro de pago por tarjeta de crédito |  No tiene impacto en la arquitectura|
| FONDA_RF_FO_5_3 | El sistema deberá manejar el registro del porcentaje de propinas |  No tiene impacto en la arquitectura|
| FONDA_RF_FO_5_4 | El sistema deberá procesar el pago de la orden |  No tiene impacto en la arquitectura|
| FONDA_RF_FO_5_5 | El sistema deberá manejar el registro de los pagos realizados |  No tiene impacto en la arquitectura|

------------------------------------------------------------------------
|[3 Objetivos y Limitaciones de la Arquitectura](DAS\ 3\ Objetivos\ y\ Limitaciones\ de\ la\ Arquitectura)|[Índice](DAS\ Index)|[5 Esquema Lógico](DAS\ 5\ Esquema\ Logico)|
|----------|-----------------------|------------------------------------|