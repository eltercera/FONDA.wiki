|[5 Esquema Lógico](DAS\ 5\ Esquema\ Logico)|[Índice](DAS\ Index)|[7 Implementación del Sistema](DAS\ 8\ Implementacion\ del\ Sistema)|
|-------------------|----------------------|----------------------------|
------------------------------------------------------------------------

# 6 Esquema de Procesos

[ En esta sección se describe la descomposición del sistema en procesos ligeros ( hilos individuales de control) y los procesos de peso pesado (agrupaciones de procesos ligeros ) . Organizar la sección de grupos de procesos que se comunican o interactúan . Describir las principales vías de comunicación entre procesos, como el paso de mensajes , alarmas, y cita. ]

#### 6.1 Procesos de BackOffice - Módulo 1: Módulo de ingreso, gestión de usuarios y seguridad

Diagrama de login
![Diagrama de Secuencia](images/DAS_BO_1_1.png)
Diagrama para recuperar contraseña
![Diagrama de Secuencia](images/DAS_BO_1_2.png)
Diagrama para agregar usuarios
![Diagrama de Secuencia](images/DAS_BO_1_3.png)
Diagrama para cargar usuarios
![Diagrama de Secuencia](images/DAS_BO_1_4.png)
Diagrama para modificar usuarios
![Diagrama de Secuencia](images/DAS_BO_1_5.png)




#### 6.2 Procesos de BackOffice - Módulo 2: Módulo para la gestión de restaurantes, número comensales, mesas y geoposición

Diagrama de Manejo de Restaurantes
![Diagrama de Secuencia](images/DAS_BO_2_1.png)
Diagrama de Manejo de Mesas
![Diagrama de Secuencia](images/DAS_BO_2_2.png)
Diagrama de Manejo de Categorías
![Diagrama de Secuencia](images/DAS_BO_2_3.png)

#### 6.3 Procesos de BackOffice - Módulo 3: Módulo para la gestión de menú, recomendaciones y precios
  
Diagrama de secuencia listar categoría
 ![diagrama de secuencia ](images/DiagramaSecuenciaListarCategoria.png)

Diagrama de secuencia menú del día
![diagrama de secuencia ](images/DiagramaSecuenciaMenuDelDia.png)

Diagrama de secuencia menú principal
![diagrama de secuencia ](images/DiagramaSecuenciaMenuPrincipal.png)

#### 6.4 Procesos de BackOffice - Módulo 4: Módulo para la gestión de caja
  
Diagrama de secuencia Listar Ordenes Abiertas
 [![diagrama de secuencia ](images/DS_BO_G2_M4_Ordenes_Abiertas.png)](images/DS_BO_G2_M4_Ordenes_Abiertas.png)

Diagrama de secuencia Listar Ordenes Cerradas
[![diagrama de secuencia ](images/DS_BO_G2_M4_Ordenes_Cerradas.png)](images/DS_BO_G2_M4_Ordenes_Cerradas.png)

Diagrama de secuencia Ver Detalle de la Orden
[![diagrama de secuencia ](images/DS_BO_G2_M4_Detalle_Orden.png)
](images/DS_BO_G2_M4_Detalle_Orden.png)

Diagrama de secuencia Ver Detalle de la Factura
[![diagrama de secuencia ](images/DS_BO_G2_M4_Detalle_Factura.png)](images/DS_BO_G2_M4_Detalle_Factura.png)

Diagrama de secuencia Listar Facturas
[![diagrama de secuencia ](images/DS_BO_G2_M4_Listar_Facturas.png)](images/DS_BO_G2_M4_Listar_Facturas.png)

Diagrama de secuencia Imprimir Factura
[![diagrama de secuencia ](images/DS_BO_G2_M4_Imprimir_Factura.png)](images/DS_BO_G2_M4_Imprimir_Factura.png)

Diagrama de secuencia Cerrar Caja
[![diagrama de secuencia ](images/DS_BO_G2_M4_Cerrar_Caja.png)](images/DS_BO_G2_M4_Cerrar_Caja.png)

#### 6.5 Procesos de FrontOffice - Módulo 1: Módulo para el registro y autenticación de usuarios
  
[Insertar diagramas de secuencia con su explicacion breve]

#### 6.6 Procesos de FrontOffice - Módulo 2: Módulo para el registro de restaurantes favoritos
  
Diagrama de secuencia de agregar restaurante favorito de un commensal
![Diagrama de Secuencia](images/DAS_FO_2_1.png)

Diagrama de secuencia de eliminar restaurante favorito de un commensal 
![Diagrama de Secuencia](images/DAS_FO_2_2.png)

Diagrama de secuencia de consultar la los restaurantes favoritos de un commensal logueado
![Diagrama de Secuencia](images/DAS_FO_2_3.png)

 #### 6.7 Procesos de FrontOffice - Módulo 3: Módulo para la búsqueda de restaurantes
  
 [Insertar diagramas de secuencia con su explicacion breve]

#### 6.8 Procesos de FrontOffice - Módulo 4: Módulo de reserva de mesa y arribo al restaurante
  
 [Insertar diagramas de secuencia con su explicacion breve]

#### 6.9 Procesos de FrontOffice - Módulo 5: Módulo para la gestión y pago de órdenes

Diagrama de secuencia de listar historial de pagos de un restaurante
![Diagrama de Secuencia](images/DS_FO_5_5.png)

Diagrama de secuencia de consultar orden y cierre de cuenta 
![Diagrama de Secuencia](images/DS_FO_5_1_Cierre.png)

Diagrama de secuencia de consultar factura
![Diagrama de Secuencia](images/DS_FO_5_1_Consulta.png)

------------------------------------------------------------------------
|[5 Esquema Lógico](DAS\ 5\ Esquema\ Logico)|[Índice](DAS\ Index)|[7 Implementación del Sistema](DAS\ 8\ Implementacion\ del\ Sistema)|
|-------------------|---------------------|-----------------------------|