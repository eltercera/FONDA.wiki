|[Índice](SRS-Index)|[2 Descripción general](SRS-2-Descripcion-general)|
|-------------------|--------------------------------------------------|
------------------------------------------------------------------------

# 1 Introducción

## 1.1 Propósito

El propósito de este documento es especificar las funcionalidades del sistema FONDA, el cual pretende automatizar toda la gestión desde el punto de vista de un restaurante y como también del punto de vista de sus cliente. 

Este documento va dirigido  a los usuarios desarrolladores  para utilizarse como herramienta de soporte, orientación y validación de los requerimientos.

## 1.2 Alcance

Fonda es un sistema que pretende automatizar toda la gestión de un restaurante, no solo desde el punto de vista del restaurante (BackOffice) sino tambíen desde el punto de vista del cliente (FrontOffice) ofreciendo a través de las tecnología una experiencia nueva de avanzada desde un dispositivo inteligente.

**BackOffice:** será un sistema en donde se podrá administrar los aspectos básicos de un restaurante, los cuales son:

* Gestión de usuarios, autenticación y seguridad.
* Gestión de los restaurantes, comensales, mesas y geoposición.
* Gestión de menú, recomendaciones del día y precios.
* Gestión de caja del restaurante.

**FronOffice:** será una aplicación móvil que permitirá a los comensales realizar lo siguiente:

* Registrarse como usuario.
* Gestionar sus restaurantes favoritos.
* La búsqueda de restaurantes.
* Realizar la reserva de mesas y el arrivo al restaurante.
* Realizar y pagar sus ordenes, no se podrá realizar el pago concretamente con tarjeta de débito ni de crédito.

FONDA no contempla otros procesos o funcionalidades tanto del restaurante como de sus comensales que no estén descritas en este documento.

## 1.3 Definiciones, Acrónimos y Abreviaciones

* **Aplicación móvil:** .
* **BackOffice:** Parte del sistema encargada de automatizar todo lo referente desde el punto de vista del restaurante.
* **Comensal:** .
* **FrontOffice:** Parte del sistema encargada de automatizar todo lo referente desde el punto de vista del cliente.
* **Gestión:** Se refiere al desarrollo completo de las operaciones CRUD, es decir Agregar, Consultar, Modificar y Eliminar y dependiendo del caso Activar e Desactivar.
* **Geoposición:** .
* **Menú:** .
* **Mesas:** .
* **Módulo:** .
* **Recomendaciones del día:** .
* **Restaurante:** .
* **Sistema:** .
* **Sub-sistema:** .


## 1.4 Referencias

## 1.5 Resumen

El presente documento contiene en primer lugar proveer una descripción general de FONDA y en segundo la especificación de sus requerimientos.

**Descripción general:** En esta sección se describirán los aspectos generales de FONDA, entre ellos se encuentran:

* Las Perspectivas del producto.
* Características de los usuarios.
* Restricciones.
* Suposiciones y dependencias.

**Especificación de requerimientos:** En esta sección se detallarán en gran medida los requerimientos y los casos de uso, con la finalidad de que sirvan de guía para la fase de diseño y pruebas del sistema.

FONDA se dividirá en módulos, donde por cada uno de ellos de definirán:

* Requerimientos funcionales.
* Requerimientos no funcionales.
* Casos de usos.

## 1.6 Especificación de estandares

Para efectos de este documento se establecen los siguientes estandares para la identificación de requerimientos y casos de usos.

Cada identificador es único y debe cumplir con la siguiente estructura. 

*FONDA_\< RF | RNF | CU \>\_\< FO | BO \>\_\< M \>\_\< N\>*

En donde :

*  *FONDA:* Es una constante e identifica al producto.
* *\< RF | RNF | CU \>* : representa que es lo que se esta identificando.
 *  *RF:* Requerimiento funcional.
 *  *RNF:* Requerimiento no funcional.
 *  *CU:* Caso de uso.
* *\< FO | BO \>:* Representa al que sub-sistema que pertence.
 * *FO:* FrontOffice.
 * *BK:* BackOffice.
* *\< M \>:* Número del módulo al que pertenece.
* *\< N \>:* Número identificador.

------------------------------------------------------------------------
|[Índice](SRS-Index)|[2 Descripción general](SRS-2-Descripcion-general)|
|-------------------|--------------------------------------------------|
