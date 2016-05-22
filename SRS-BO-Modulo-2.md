|[3.1.1 BackOffice - Módulo 1](SRS-BO-Modulo-1)|[Índice](SRS-Index)|[3.1.3 BackOffice - Módulo 3](SRS-BO-Modulo-3)|
|----------------------------------------------|-------------------|----------------------------------------------|
-------------------------------------------------------------------------------------------------------------------

### 3.1.2 BackOffice - Módulo 2: Módulo para la gestión de restaurantes, número de comensales, mesas y geoposición

#### 3.1.2.1 Propósito

El Módulo 2, está destinado a la gestión de restaurantes, permitiendo consultar, agregar, modificar, activar o desactivar restaurantes, también se encargará de la gestión de mesas, se podrá consultar, agregar, modificar y activar o desactivar mesas. Se manejará el número de comensales en el restaurante y su geoposición. Éste módulo será usado por un usuario administrador dentro del restaurante.


#### 3.1.2.2 Requerimientos funcionales

| Identificador | Requerimiento | Prioridad |
|:-------------:|:--------------|:---------:|
| FONDA_RF_BO_2_1 | El sistema deberá permitir agregar nuevos restaurantes.| Alta |
| FONDA_RF_BO_2_2 | El sistema deberá permitir actualizar los datos de los restaurantes registrados.| Media |
| FONDA_RF_BO_2_3 | El sistema deberá permitir activar restaurantes registrados.| Baja |
| FONDA_RF_BO_2_4 | El sistema deberá permitir desactivar restaurantes registrados.| Baja |
| FONDA_RF_BO_2_5 | El sistema deberá permitir agregar nuevas mesas en un restaurante.| Alta |
| FONDA_RF_BO_2_6 | El sistema deberá permitir actualizar los datos de las mesas en los restaurantes registrados. | Media |
| FONDA_RF_BO_2_7 | El sistema deberá permitir activar las mesas de un restaurante. | Alta |
| FONDA_RF_BO_2_8 | El sistema deberá permitir desactivar las mesas de un restaurante. | Alta |
| FONDA_RF_BO_2_9 | El sistema deberá consultar Restaurantes | Alta |
| FONDA_RF_BO_2_10| El sistema deberá detectar cuando un comensal llegue a un restaurante. | Media |
| FONDA_RF_BO_2_11 | El sistema deberá permitir consultar las mesas de un restaurante. | Media |

#### 3.1.2.3 Casos de uso

| Identificador | FONDA_CU_BO_2_1 |
|-------------:|:------------|
| Caso de uso | Crear nuevo restaurante. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de restaurantes. |
| **Condición final de éxito** | Se registra satisfactoriamente un nuevo restaurante. |
| **Condición Final de Fallo** | El sistema falla al registrar un nuevo restaurante.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario selecciona la opción de "Nuevo restaurante" en la sección de gestión de restaurantes. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de restaurantes.
* 3. Seleccionar la opción "Nuevo restaurante".
* 4. Llenar todos los campos requeridos del nuevo restaurante.
* 5. Seleccionar el botón de "Finalizar".
* 6. Se listan los restaurantes registrados.
* 7. Se muestran los restaurantes registrados.
* 8. El CU termina.

##### Extensiones
* 4.1 El usuario no ingresa los datos obligatorios o los ingresa incorrectamente
 * 4.1.1 El sistema informa que debe ingresar todos los datos requeridos y en el formato correcto

***
| Identificador | FONDA_CU_BO_2_2 |
|-------------:|:------------|
| Caso de uso | Editar restaurante. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de restaurantes. |
| **Condición final de éxito** | Se edita satisfactoriamente un restaurante. |
| **Condición Final de Fallo** | El sistema falla al editar un restaurante.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario selecciona la opción de "Editar restaurante" en la sección de gestión de restaurantes. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de restaurantes.
* 3. Seleccionar la opción "Editar restaurante".
* 4. Edita la información deseada del restaurante.
* 5. Seleccionar el botón de "Finalizar".
* 6. El CU termina.

##### Extensiones
* 4.1 El usuario no ingresa los datos obligatorios o los ingresa incorrectamente
 * 4.1.1 El sistema informa que debe ingresar todos los datos requeridos y en el formato correcto

***
| Identificador | FONDA_CU_BO_2_3 |
|-------------:|:------------|
| Caso de uso | Activar restaurante. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de restaurantes. |
| **Condición final de éxito** | Se activa satisfactoriamente un restaurante. |
| **Condición Final de Fallo** | El sistema falla al activar un restaurante.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario selecciona la opción de "Activar restaurante" en la sección de gestión de restaurantes. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de restaurantes.
* 3. Seleccionar la opción "Activar restaurante".
* 4. El CU termina.

***
| Identificador | FONDA_CU_BO_2_4 |
|-------------:|:------------|
| Caso de uso | Desactivar restaurante. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de restaurantes. |
| **Condición final de éxito** | Se desactiva satisfactoriamente un restaurante. |
| **Condición Final de Fallo** | El sistema falla al desactivar un restaurante.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario selecciona la opción de "Desactivar restaurante" en la sección de gestión de restaurantes. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de restaurantes.
* 3. Seleccionar la opción "Desactivar restaurante".
* 4. El CU termina.

***
| Identificador | FONDA_CU_BO_2_5 |
|-------------:|:------------|
| Caso de uso | Crear nueva mesa. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de mesas. |
| **Condición final de éxito** | Se registra satisfactoriamente una nueva mesa. |
| **Condición Final de Fallo** | El sistema falla al registrar una nueva mesa.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario selecciona la opción de "Nueva mesa" en la sección de gestión de mesas. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de mesas.
* 3. Seleccionar la opción "Nueva mesa".
* 4. Llenar todos los campos requeridos del nuevo mesa.
* 5. Seleccionar el botón de "Finalizar".
* 6. Se listan los mesas registrados.
* 7. Se muestran los mesas registrados.
* 8. El CU termina.

##### Extensiones
* 4.1 El usuario no ingresa los datos obligatorios o los ingresa incorrectamente
 * 4.1.1 El sistema informa que debe ingresar todos los datos requeridos y en el formato correcto

***
| Identificador | FONDA_CU_BO_2_6 |
|-------------:|:------------|
| Caso de uso | Editar mesa. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de mesas. |
| **Condición final de éxito** | Se edita satisfactoriamente una mesa. |
| **Condición Final de Fallo** | El sistema falla al editar una mesa.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario selecciona la opción de "Editar mesa" en la sección de gestión de mesas. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de mesas.
* 3. Seleccionar la opción "Editar mesas".
* 4. Edita la información deseada del mesa.
* 5. Seleccionar el botón de "Finalizar".
* 6. El CU termina.

##### Extensiones
* 4.1 El usuario no ingresa los datos obligatorios o los ingresa incorrectamente
 * 4.1.1 El sistema informa que debe ingresar todos los datos requeridos y en el formato correcto

***
| Identificador | FONDA_CU_BO_2_7 |
|-------------:|:------------|
| Caso de uso | Activar mesa. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de mesas. |
| **Condición final de éxito** | Se activa satisfactoriamente una mesa. |
| **Condición Final de Fallo** | El sistema falla al activar una mesa.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario selecciona la opción de "Activar mesa" en la sección de gestión de mesas. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de mesas.
* 3. Seleccionar la opción "Activar mesa".
* 4. El CU termina.

***
| Identificador | FONDA_CU_BO_2_8 |
|-------------:|:------------|
| Caso de uso | Desactivar mesa. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de mesas. |
| **Condición final de éxito** | Se desactiva satisfactoriamente una mesa. |
| **Condición Final de Fallo** | El sistema falla al desactivar una restaumesarante.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario selecciona la opción de "Desactivar mesa" en la sección de gestión de mesas. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de mesas.
* 3. Seleccionar la opción "Desactivar mesas".
* 4. El CU termina.

***
| Identificador | FONDA_CU_BO_2_9 |
|-------------:|:------------|
| Caso de uso | Consultar restaurantes. |
| **Precondición** | Iniciar sesión con rol administrador.<br> Ingresar en la sección de gestión de restaurantes. |
| **Condición final de éxito** | Se mostrará satisfactoriamente . |
| **Condición Final de Fallo** | El sistema no puene listar lo restaurantes.
| **Actor(es) Primario(s)** | Usuario administrador |
| Disparador | El usuario ingresa en la gestión de restaurantes. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador.
* 2. Dirigirse a la sección de gestión de restaurantes.
* 3. El CU termina.

***
| Identificador | FONDA_CU_BO_2_10 |
|-------------:|:------------|
| Caso de uso | Geolocalización. |
| **Precondición** | Comensal tiene una reserva asociada |
| **Condición final de éxito** | Se muestra el aviso de que el comensal llegó al restaurante . |
| **Condición Final de Fallo** | No se muestra el aviso de que el comensal llegó al restaurante.
| **Actor(es) Primario(s)** | Sistema|
| Disparador | El cliente llega al restaurante. |

##### Escenario Principal de Éxito 
* 1. Se hace una reservación.
* 2. El sistema compara la posición del cliente con el restaurante.
* 3. El sistema avisa que el comensal llegó
* 4. El CU termina.

***
| Identificador | FONDA_CU_BO_2_11 |
|-------------:|:------------|
| Caso de uso | Consultar mesas. |
| **Precondición** | Iniciar sesión con rol administrador de restaurante.<br> Ingresar en la sección de gestión de mesas. |
| **Condición final de éxito** | Se mostrará satisfactoriamente . |
| **Condición Final de Fallo** | El sistema no puene listar las mesas.
| **Actor(es) Primario(s)** | Usuario administrador de Restaurante |
| Disparador | El usuario ingresa en la gestión de mesas. |

##### Escenario Principal de Éxito 
* 1. Iniciar sesión con rol administrador de restaurante.
* 2. Dirigirse a la sección de gestión de mesas.
* 3. El CU termina.

-------------------------------------------------------------------------------------------------------------------
|[3.1.1 BackOffice - Módulo 1](SRS-BO-Modulo-1)|[Índice](SRS-Index)|[3.1.3 BackOffice - Módulo 3](SRS-BO-Modulo-3)|
|----------------------------------------------|-------------------|----------------------------------------------|