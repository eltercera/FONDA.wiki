|[4 Vistas de Casos de Uso](DAS\ 4\ Vistas\ de\ Casos\ de\ Uso)|[Índice](DAS\ Index)|[6 Esquema de Procesos](DAS\ 6\ Esquema\ de\ Procesos)|
|-------------------|-------------------------|-------------------------|
------------------------------------------------------------------------

# 5 Esquema Lógico

Para la implementación del sistema se utilizaran la estructura de clases que se muestra en la figura "Diagrama de Dominio de Clases"

![Diagrama de Dominio de Clases](images/Dominio_de_Clases.png)

## 5.1 Descomposición del Modelo de Diseño

Estructuras significativas del diseño:

* Commensal: Representa la sesión del comensal en el sistema por la cual realizara las reservaciones y ordenes, tiene asociada la cuenta de usuario para el ingreso al sistema y los perfiles que pertenecen a esta.
* Employee: Representa al empleado del restaurante, engloba los datos genéricos de una persona y el rol que desempeña en el restaurante.
* Invoice: Es el registro de facturación realizado por la caja del restaurante hacia un comensal. Contiene los pedidos que realizo una mesa, el comensal responsable de efectuar el pago y medio de pago que se aplico.
* Reservation: Representa la reservación de un comensal en un restaurante, contiene los datos de la fecha en que se hizo la reserva, la fecha de reservación, la cantidad de puestos, la mesa y el restaurante en que se hizo la reservación.
* Restaurant: Contiene la información pertinente del restaurante como el nombre, hora de cierre, ranking, coordenas, empleados, mesas, menúes, entre otros.
* Profile: Simboliza un perfil asociado a la cuenta de usuario con el cual se realizan las ordenes en el restaurante.
* DishOrder: Registro de un platillo asociado a la cuenta de pedidos de un perfil, contiene el plato solicitado y su cantidad.
* Dish: Representa el plato del menú con su respectiva información de descripción, costo e imagen.
* MenuCategory: Conforma el menú de un restaurante englobando los platillos de un restaurante según una categoría 
* Table: Representa el numero de la mesa de un restaurante con su capacidad.




## 5.2 Diseño de Paquetes

![Diagrama de Dominio de Clases](images/Clase_Status.png)

![Diagrama de Dominio de Clases](images/Clases_Herencias.png)





------------------------------------------------------------------------
|[4 Vistas de Casos de Uso](DAS\ 4\ Vistas\ de\ Casos\ de\ Uso)|[Índice](DAS\ Index)|[6 Esquema de Procesos](DAS\ 6\ Esquema\ de\ Procesos)|
|-------------------|------------------------|--------------------------|