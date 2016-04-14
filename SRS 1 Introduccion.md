|[Índice](SRS-Index)|[2 Descripción general](SRS-2-Descripcion-general)|
|-------------------|--------------------------------------------------|
------------------------------------------------------------------------

# 1 Introducción

## 1.1 Propósito

El presente documento tiene como propósito especificar las funcionalidades del sistema FONDA, el cual pretende automatizar toda la gestión de restaurantes, enfocado tanto en el punto de vista del restaurante como el de sus clientes.

Este documento va dirigido  a los sus usuarios y desarrolladores para utilizarse como herramienta de soporte, orientación y validación de los requerimientos.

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

* **Aplicación móvil** es aquella desarrollada especialmente para ser ejecutada en dispositivos móviles como un teléfono.
* **BackOffice:** Parte del sistema encargada de automatizar todo lo referente desde el punto de vista del restaurante.
* **Comensal:** Son todos los clientes que asisten a comer al un restaurante.
* **FrontOffice:** Parte del sistema encargada de automatizar todo lo referente desde el punto de vista del cliente.
* **Gestión:** Se refiere al desarrollo completo de las operaciones CRUD, es decir Agregar, Consultar, Modificar y Eliminar y dependiendo del caso Activar e Desactivar.
* **Geoposición:** Posición de un objeto en el mapa, esta se expresa en latitud y longitud.
* **Menú:** Es un documento ofrecido en los restaurantes en el que se muestra a los clientes una secuencia o lista de posibles opciones disponibles para un cliente.
* **Mesa:**  Lugar de un restaurante donde se sientan a comer una o varias personas.
* **Módulo:** Es un software que agrupa un conjunto de subprogramas , estructuras de datos y funcionalidades de un sistema. Los módulos son unidades que pueden ser compiladas por separado y los hace reusables y permite que múltiples programadores trabajen en diferentes módulos en forma simultánea. En este caso el sistema se divide en 9 modulos.
* **Recomendaciones del día:** Plato preparado especialmente por el chef del restaurante el mismo de dia.
* **Restaurante:** Establecimento al que asisten los clientes para comer.
* **Sistema:** Es un conjunto de partes o elementos organizadas y relacionadas que interactúan entre sí para lograr un objetivo. Los sistemas reciben (entrada) datos, energía o materia del ambiente y proveen (salida) información, energía o materia.
* **Sub-sistema:**  Es un conjunto de elemento interrelacionados que, en sí mismo, es un sistema, pero a la vez es parte de un sistema superior.


## 1.4 Referencias

* Institute of electrical and electronics engineers,, I.E.E.E. (1998). IEEE Recommended Practice for Software Requirements SpeciÞcations. : United States of America.
* Carlo magurno, C.M. (2016). FONDA PROYECTO DE DESARROLLO DE SOFTWARE 1516B SECCIÓN 1. Caracas

## 1.5 Resumen

El presente documento se encuentra dividido en las siguientes secciones:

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
