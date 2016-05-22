|[3 Objetivos y Limitaciones de la Arquitectura](DAS\ 3\ Objetivos\ y\ Limitaciones\ de\ la\ Arquitectura)|[Índice](DAS\ Indice)|[5 Esquema Lógico](DAS\ 5\ Esquema\ Logico)|
|----------|-----------------------|------------------------------------|
------------------------------------------------------------------------

# 4 Vistas de Casos de Uso

[ Esta sección lista los casos de uso o escenarios a partir del modelo de casos de uso, si representan importancia en la funcionalidad o si tienen una arquitectura de gran cobertura o ilustran un procedimiento específico, delicado punto de la arquitectura. ]
[Breve Descripcion.]

El sistema FONDA consta de una serie de funcionalidades agrupadas por módulos según los componentes que lo conforman. El BackOffice, que se encarga de la gestión de restaurante contiene las funcionalidades para el manejo y control de: empleados, mesas, ubicación, menú, administración, entre otros servicios del restaurante. Mientras que el FrontOffice, maneja la búsqueda de restaurante, reservación de mesa y elaboración de ordenes, que el comensal pueda solicitar de manera remota, por medio de un dispositivo telefónico Android.

[Si se tiene, insertar el diagrama de casos de uso de todo el sistema o por cada uno de los componentes.]

#### 4.1 BackOffice - Módulo 1: Módulo de ingreso, gestión de usuarios y seguridad

[Resumen o breve explicacion del modulo]

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | [Nombre]:[que hace]. . . | [Si/No] [Como] |
| FONDA_RF_BO_1_2 |  [Nombre]:[que hace]. . . | [Si/No] [Como]|
| FONDA_RF_BO_1_3 |  [Nombre]:[que hace]. . . | [Si/No] [Como] |


#### 4.2 BackOffice - Módulo 2: Módulo para la gestión de restaurantes, comensales, mesas y geoposición

[Resumen o breve explicacion del modulo]

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | [Nombre]:[que hace]. . . | [Si/No] [Como] |
| FONDA_RF_BO_1_2 |  [Nombre]:[que hace]. . . | [Si/No] [Como]|
| FONDA_RF_BO_1_3 |  [Nombre]:[que hace]. . . | [Si/No] [Como] |

#### 4.3 BackOffice - Módulo 3: Módulo para la gestión de menú, recomendaciones y precios
  
  [Resumen o breve explicacion del modulo]

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | [Nombre]:[que hace]. . . | [Si/No] [Como] |
| FONDA_RF_BO_1_2 |  [Nombre]:[que hace]. . . | [Si/No] [Como]|
| FONDA_RF_BO_1_3 |  [Nombre]:[que hace]. . . | [Si/No] [Como] |

#### 4.4 BackOffice - Módulo 4: Módulo para la gestión de caja
  
  [Resumen o breve explicacion del modulo]

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | [Nombre]:[que hace]. . . | [Si/No] [Como] |
| FONDA_RF_BO_1_2 |  [Nombre]:[que hace]. . . | [Si/No] [Como]|
| FONDA_RF_BO_1_3 |  [Nombre]:[que hace]. . . | [Si/No] [Como] |

#### 4.5 FrontOffice - Módulo 1: Módulo para el registro y autenticación de usuarios
  
Engloba las funcionalidades para el registro e ingreso de comensales a la aplicación. En la figura "Caso de Uso - Registro y Autentificación" se muestran los procesos de usuarios que serán desarrollados en este modulo.

![Caso de Uso - Registro y Autentificación](images/DCU_FO_1_1.png)


[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_CU_FO_1_1 | Registro de Cuenta de usuario: Permite al comensal crearse una cuenta para ingresar al sistema.| Si tiene impacto en la arquitectura debido a que crea la cuenta a la cual estaran asociados los procesos de reservacion y solicitud de ordenes del sistema de FrontOffice |
| FONDA_CU_FO_1_2 | Inicio de sesion de usuario: Verifica la cuenta de usuario y realiza el ingreso de un dispositivo al FrontOffice.| No tiene impacto en la arquitectura, solo permite el ingreso al FrontOffice|
| FONDA_CU_FO_1_3 | Confirmacion cuenta del usuario: Comprueba los datos ingresados para el inicio de sesión de una cuenta de usuario (correo y contraseña) con los datos asentados en la base de datos. | No tiene impacto en la arquitectura. |
| FONDA_CU_FO_1_4 | Cierre de sesion de usuario: Deshabilita el token asociado al dispositivo desde el cual se realiza la solicitud de cierre de sesión. | No tiene impacto en la arquitectura|
| FONDA_CU_FO_1_5 | Modificacion de perfil de usuario: Cambio de la informacion asentada en la base de datos del perfil asociado a la cuenta de usuario |  No tiene impacto en la arquitectura|
| FONDA_CU_FO_1_6 | Recuperacion de contraseña: -Por definir-|  No tiene impacto en la arquitectura |
| FONDA_CU_FO_1_7 | Cambio de estatus de la cuenta de usuario: Habilitar o deshabilitar la cuenta de usuario. |No tiene impacto en la arquitectura|

#### 4.6 FrontOffice - Módulo 2: Módulo para el registro de restaurantes favoritos
  
Engloba las funcionalidad para el registro de restaurantes favoritos. En la figura "Caso de Uso - Registro de Restaurantes Favoritos" se muestran
los procesos.

![Caso de Uso - Registro de Restaurantes Favoritos](imagenes/DCU_FO_2_1.png)

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | [Nombre]:[que hace]. . . | [Si/No] [Como] |
| FONDA_RF_BO_1_2 |  [Nombre]:[que hace]. . . | [Si/No] [Como]|
| FONDA_RF_BO_1_3 |  [Nombre]:[que hace]. . . | [Si/No] [Como] |

 #### 4.7 FrontOffice - Módulo 3: Módulo para la búsqueda de restaurantes
  
  [Resumen o breve explicacion del modulo]

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | [Nombre]:[que hace]. . . | [Si/No] [Como] |
| FONDA_RF_BO_1_2 |  [Nombre]:[que hace]. . . | [Si/No] [Como]|
| FONDA_RF_BO_1_3 |  [Nombre]:[que hace]. . . | [Si/No] [Como] |

#### 4.8 FrontOffice - Módulo 4: Módulo de reserva de mesa y arribo al restaurante
  
  [Resumen o breve explicacion del modulo]

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | [Nombre]:[que hace]. . . | [Si/No] [Como] |
| FONDA_RF_BO_1_2 |  [Nombre]:[que hace]. . . | [Si/No] [Como]|
| FONDA_RF_BO_1_3 |  [Nombre]:[que hace]. . . | [Si/No] [Como] |

#### 4.9 FrontOffice - Módulo 5: Módulo para la gestión y pago de órdenes
  
  [Resumen o breve explicacion del modulo]

[Insertar Diagrama]

| Identificador | Caso de uso | Impacto en la arquitectura |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_1_1 | [Nombre]:[que hace]. . . | [Si/No] [Como] |
| FONDA_RF_BO_1_2 |  [Nombre]:[que hace]. . . | [Si/No] [Como]|
| FONDA_RF_BO_1_3 |  [Nombre]:[que hace]. . . | [Si/No] [Como] |

------------------------------------------------------------------------
|[3 Objetivos y Limitaciones de la Arquitectura](DAS\ 3\ Objetivos\ y\ Limitaciones\ de\ la\ Arquitectura)|[Índice](DAS\ Indice)|[5 Esquema Lógico](DAS\ 5\ Esquema\ Logico)|
|----------|-----------------------|------------------------------------|