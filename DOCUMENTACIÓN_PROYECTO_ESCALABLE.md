**Documento Técnico de Arquitectura y Estrategia de Diseño — LogiTech Solutions S.A.**

Herramientas transversales del proyecto
Para la gestión, documentación y modelado del proyecto se utilizarán herramientas estándar de la industria, de acuerdo con los requerimientos establecidos para el desarrollo del proyecto integrador.
Gestión del proyecto 

**Herramienta utilizada: Trello.**
Se utiliza para organizar y controlar las actividades del proyecto, permitiendo distribuir tareas entre los integrantes del equipo y mantener seguimiento sobre su estado de avance.
Su uso nos permite tener una mejor gestión de las actividades desarrolladas durante las distintas fases del proyecto.
Documentación técnica 

**Herramienta utilizada: GitHub Wiki.**
Se utiliza como plataforma de documentación técnica del proyecto, permitiendo registrar de forma colaborativa los análisis, avances y resultados obtenidos durante cada fase.
Su utilización permite mantener la documentación centralizada y actualizarla de manera incremental conforme avance el proyecto.
Modelado y arquitectura 

**Herramienta utilizada: Draw.io.**
Se utiliza para la elaboración de los diagramas y modelos técnicos requeridos durante el desarrollo del proyecto.
Los modelos realizados mediante esta herramienta serán incorporados a la documentación técnica.

**FASE I. Gobernanza y Estrategia de Diseño**
**1. Selección y justificación de la estrategia de diseño**
Esta fase establece la estrategia de diseño que regirá el desarrollo del proyecto de LogiTech Solutions S.A., considerando las condiciones actuales de la organización y la necesidad de reducir riesgos asociados a retrasos y problemas de calidad.
Para elegir la estrategia de diseño se tomó en cuenta la situación actual de LogiTech, la necesidad de avanzar y entregar resultados en tiempos reducidos, realizar pruebas durante el desarrollo y considerar constantemente la retroalimentación de los usuarios para ir ajustando la solución según sus necesidades.

**1.1 Contexto de LogiTech Solutions S.A.**
LogiTech Solutions S.A. es una empresa distribuidora B2B y B2C de insumos tecnológicos que durante el último año experimentó un crecimiento del 300% en sus ventas.
Actualmente su operación se sostiene principalmente sobre archivos Microsoft Excel independientes utilizados para administrar el inventario, la cartera de clientes y el registro de ventas.
El crecimiento de la empresa ha evidenciado limitaciones importantes en este modelo de trabajo entre las cuales se identifican:
•	Ventas de productos sin disponibilidad real de stock.
•	Clientes duplicados y falta de trazabilidad sobre sus límites de crédito.
•	Demoras en los procesos de bodega debido al uso de guías impresas y búsqueda manual de productos.
•	Ausencia de reportes en tiempo real para apoyar la toma de decisiones.
Estas condiciones generan la necesidad de modernizar los procesos actuales mediante una solución integrada y de establecer una estrategia de diseño que permita validar tempranamente las funcionalidades antes de avanzar hacia su implementación definitiva.

**1.2 Estrategia seleccionada — Desarrollo Rápido de Aplicaciones (RAD)**
Estrategia seleccionada: Desarrollo Rápido de Aplicaciones (RAD).
RAD fue seleccionada debido a su orientación hacia ciclos de desarrollo cortos, construcción de prototipos y participación frecuente de los usuarios durante el proceso de validación.
Estas características presentan una relación directa con el contexto de LogiTech, debido a que la empresa requiere modernizar procesos operacionales críticos y comprobar progresivamente que la solución propuesta responda a las necesidades de Bodega, Ventas y Gerencia.
La utilización de RAD permite detectar problemas durante las primeras etapas, incorporar observaciones de los usuarios y realizar ajustes antes de que una funcionalidad sea considerada definitiva.


**2. Argumentación técnica**
El Desarrollo Rápido de Aplicaciones se caracteriza por utilizar un proceso iterativo basado en la construcción y evaluación progresiva de prototipos.
La estrategia considera cinco etapas principales:
1.	Modelado de negocios.
2.	Modelado de datos.
3.	Modelado de procesos.
4.	Generación de aplicaciones.
5.	Pruebas y rotación.
Esta estructura resulta compatible con las necesidades técnicas de LogiTech debido a que permite representar inicialmente los procesos actuales y posteriormente validar su funcionamiento mediante prototipos.
Uno de los procesos críticos corresponde a la Gestión de Ventas. El sistema deberá verificar automáticamente la disponibilidad de stock y el límite de crédito del cliente antes de aprobar una operación. Una vez aprobada deberá generar una Orden de Venta, reservar el stock correspondiente e informar a Bodega.Mediante RAD, este proceso puede ser desarrollado y validado de manera incremental, permitiendo que los Ejecutivos de Ventas comprueben tempranamente si el flujo propuesto responde adecuadamente a su operación diaria.
El mismo principio puede aplicarse al proceso de preparación y despacho. Los Operarios de Bodega deberán visualizar las órdenes pendientes, realizar el picking mediante escaneo de productos, actualizar el estado del inventario y generar la información necesaria para el despacho.
La construcción de prototipos permite validar estas operaciones antes de realizar una implementación definitiva, reduciendo el riesgo de detectar errores funcionales en etapas avanzadas del proyecto.

Otro aspecto relevante corresponde a las diferencias existentes entre los perfiles de usuario. Bodega utiliza tablets y lectores de códigos de barras, Ventas trabaja principalmente desde computadores de escritorio y Gerencia requiere acceso mediante laptop y smartphone.
RAD nos permite evaluar de manera progresiva las necesidades de cada perfil y realizar ajustes a partir de la retroalimentación obtenida durante las pruebas.
Por lo tanto, la estrategia seleccionada presenta compatibilidad con dos necesidades centrales del proyecto: iteración rápida y creación de prototipos funcionales para validación temprana.

**3. Análisis organizacional**
La implementación de RAD requiere participación de los usuarios involucrados en los procesos de LogiTech, ya que la validación de los prototipos constituye una parte fundamental de la estrategia.
Los principales usuarios considerados en el proyecto corresponden a Operarios de Bodega, Ejecutivos de Ventas y Gerencia General.
Operarios de Bodega
Su participación se orienta a validar los procesos relacionados con recepción de mercadería, visualización de órdenes, picking, escaneo de productos y preparación de despachos.
La participación directa de este perfil permite comprobar que las funcionalidades propuestas sean compatibles con las condiciones reales de trabajo dentro de la bodega.
Ejecutivos de Ventas
Su participación se relaciona principalmente con la validación de clientes, cotizaciones, disponibilidad de stock, límites de crédito y generación de órdenes de venta.
La retroalimentación de este perfil permite verificar que las operaciones frecuentes puedan realizarse de manera eficiente y que el sistema responda adecuadamente a las necesidades del proceso comercial.
Gerencia General
Su participación se concentra en la validación de la información utilizada para la toma de decisiones, principalmente ventas, productos con stock crítico, situación de créditos e indicadores de gestión.
La incorporación de estos usuarios durante las distintas iteraciones permite detectar necesidades o problemas antes de finalizar el desarrollo de cada funcionalidad.
Desde el punto de vista de los tiempos de entrega, RAD permite dividir el proyecto en incrementos y validar cada uno de ellos de forma independiente. Esto reduce la necesidad de esperar hasta el término completo del sistema para identificar errores y disminuye el impacto de modificaciones tardías.
Como requisito organizacional, la estrategia requiere disponibilidad periódica de representantes de las áreas involucradas para participar en las pruebas y entregar retroalimentación sobre los prototipos desarrollados.


**4. Matriz de riesgos inicial**
La selección de RAD permite reducir riesgos asociados principalmente a errores detectados tardíamente, deficiencias de diseño inicial y falta de participación de los usuarios.

**R-01. Inicio del desarrollo sin una base de diseño suficiente**
Error: Se comenzar la construcción sin establecer previamente una base adecuada de diseño.
Probabilidad: Alta.
Impacto: Alto.
Consecuencia: desarrollo de funcionalidades que no representen correctamente los procesos y requerimientos de LogiTech, generando modificaciones posteriores y posibles retrasos.
Mitigación mediante RAD: realizar inicialmente el modelado de negocios, datos y procesos antes de avanzar hacia la generación de aplicaciones. Los resultados obtenidos son validados progresivamente antes de continuar con nuevas iteraciones.

**R-02. Detección tardía de errores de calidad**
Error: Descuidar la calidad durante las primeras etapas y detectar los problemas cuando el costo de modificación es mayor.
Probabilidad: Alta.
Impacto: Alto.
Consecuencia: correcciones significativas durante etapas avanzadas del proyecto, afectando los tiempos de entrega y aumentando el esfuerzo requerido.
Mitigación mediante RAD: evaluar y probar los prototipos durante cada iteración, permitiendo detectar problemas antes de avanzar hacia etapas posteriores.

**R-03. Desarrollo sin participación suficiente de los usuarios**
Error: Desarrollar una solución sin validar periódicamente si responde a las necesidades reales de quienes utilizarán el sistema.
Probabilidad: Media.
Impacto: Alto.
Consecuencia: implementación de funcionalidades o interfaces poco adecuadas para las operaciones de Bodega, Ventas o Gerencia.
Mitigación mediante RAD: incorporar representantes de los distintos perfiles durante las pruebas de los prototipos, utilizando su retroalimentación para realizar ajustes durante el proceso de desarrollo.

**FASE II: Levantamiento de Requerimientos y Evaluación Comercial** 

La presente fase tiene como finalidad delimitar los requerimientos principales del nuevo sistema de LogiTech Solutions S.A., establecer las restricciones que deben considerarse durante su diseño y evaluar las alternativas de adquisición de un sistema comercial o desarrollo de una solución propia. 

A partir de los requerimientos identificados se realiza una comparación entre ambas alternativas, considerando aspectos técnicos, económicos y operacionales, con el objetivo de seleccionar la opción que presente una mayor conveniencia para la empresa. 

2. **Categorización y Priorización de Requerimientos** 

Los requerimientos fueron identificados a partir del Anexo de Requerimientos de LogiTech Solutions y clasificados según su nivel de importancia operacional. 

Se utilizan las categorías Critical, Important y Nice-to-have para diferenciar las funcionalidades indispensables de aquellas que pueden ser incorporadas con menor prioridad. 

2.1 **Requerimientos Mandatorios — Critical **

Los requerimientos mandatorios corresponden a funcionalidades necesarias para realizar correctamente los procesos principales de LogiTech. La ausencia de alguno de ellos puede afectar directamente la operación del sistema. 

**RF-01. Validación de stock y límite de crédito** 

**Categoría: Critical.** 

**Descripción**: El sistema debe verificar automáticamente la disponibilidad de stock y el límite de crédito disponible del cliente antes de aprobar y generar una Orden de Venta. 

**Justificación**: Evita la generación de ventas sin disponibilidad real de productos y reduce el riesgo de aprobar operaciones que excedan el crédito autorizado del cliente. 

**RF-02. Generación de Orden de Venta y reserva de stock** 

**Categoría: Critical.** 

**Descripción**: Una vez aprobada la operación, el sistema debe generar la Orden de Venta correspondiente y modificar el stock requerido al estado de reservado. 

**Justificación**: Permite asegurar la disponibilidad de los productos asociados a una venta previamente aprobada y evita que las mismas unidades sean comprometidas en otras operaciones. 

**RF-03. Picking y actualización de inventario** 

**Categoría: Critical.** 

**Descripción**: El sistema debe permitir al Operario de Bodega realizar el picking mediante el escaneo de los productos asociados a una Orden de Venta. Una vez confirmado el proceso, el stock debe cambiar desde el estado reservado a descontado. 

**Justificación**: Permite mantener actualizado el inventario durante la preparación de pedidos y mejora la trazabilidad de los productos retirados físicamente desde Bodega. 

**RF-04. Gestión de despacho y facturación** 

**Categoría: Critical.** 

**Descripción**: El sistema debe generar la Guía de Despacho, registrar el transportista asociado y permitir actualizar el pedido al estado de entregado. Una vez confirmada la entrega, se debe iniciar el proceso de facturación correspondiente. 

**Justificación**: Permite controlar el proceso completo desde la preparación del pedido hasta su entrega y posterior facturación. 

**RF-05. Gestión centralizada de clientes** 

**Categoría: Critical.** 

**Descripción**: El sistema debe mantener la información de los clientes en un registro centralizado, utilizando el RUT como dato validado y evitando duplicidad de registros. 

**Justificación**: La situación actual presenta clientes duplicados y problemas de trazabilidad relacionados con los límites de crédito. La centralización de los datos permite utilizar información consistente durante las operaciones de venta. 

**RF-06. Gestión centralizada del catálogo de productos **

**Categoría: Critical.** 

**Descripción**: El sistema debe mantener un catálogo centralizado de productos utilizando un SKU único para identificar cada producto. 

**Justificación**: El control correcto del inventario requiere que cada producto pueda ser identificado de forma única y utilizado consistentemente durante los procesos de venta, reserva, picking y despacho. 

**2.2 Requerimientos Esenciales — Important** 

Los requerimientos esenciales corresponden a funcionalidades relevantes para mejorar la operación y facilitar el trabajo de los usuarios, pero cuya ausencia temporal no necesariamente impide la ejecución completa del proceso principal. 

**RF-07. Alertas a Bodega **

**Categoría: Important.** 

**Descripción:** El sistema debe informar a Bodega cuando una nueva Orden de Venta haya sido aprobada y se encuentre disponible para preparación. 

**Justificación:** Facilita la coordinación entre Ventas y Bodega y permite iniciar oportunamente el proceso de preparación del pedido. 

**RF-08. Alertas de stock mínimo **

**Categoría: Important.** 

**Descripción:** El sistema debe permitir identificar productos cuyo inventario alcance el nivel mínimo de stock establecido. 

**Justificación:** Facilita la detección anticipada de productos que requieren reposición y disminuye el riesgo de quiebres de inventario. 

**RF-09. Dashboard gerencial** 

**Categoría: Important.** 

**Descripción:** El sistema debe entregar a Gerencia un panel de información que permita visualizar ventas diarias, productos con stock crítico y situación de crédito de los clientes. 

**Justificación:** La empresa actualmente no dispone de información en tiempo real para apoyar la toma de decisiones, por lo que esta funcionalidad permite centralizar los principales indicadores requeridos por Gerencia. 

**RF-10. Exportación de información a PDF **

**Categoría: Important.** 

**Descripción:** El sistema debe permitir a Gerencia exportar reportes y resultados en formato PDF. 

**Justificación:** Facilita la distribución y presentación de la información generada por el sistema. 

**2.3 Requerimientos Deseados — Nice-to-have **

Los requerimientos deseados corresponden a funcionalidades que pueden proporcionar valor adicional, pero no son necesarias para el funcionamiento inicial del sistema. 

**RF-11. Análisis predictivo de información** 

**Categoría: Nice-to-have.** 

**Descripción:** Incorporación futura de herramientas que permitan analizar tendencias de ventas y comportamiento del inventario. 

**Justificación:** Puede apoyar decisiones estratégicas a partir del análisis histórico de los datos una vez que el nuevo sistema cuente con información suficiente y confiable. 

**Observación:** Esta funcionalidad corresponde a una mejora propuesta y no a un requerimiento obligatorio establecido actualmente por LogiTech. 

**RF-12. Reportería analítica avanzada **

**Categoría: Nice-to-have.** 

**Descripción:** Incorporación futura de reportes analíticos adicionales a los indicadores operacionales requeridos inicialmente. 

**Justificación:** Puede ampliar las capacidades de análisis de Gerencia sin afectar el funcionamiento de los procesos principales. 

**Observación:** Esta funcionalidad corresponde a una mejora propuesta para futuras etapas del sistema. 

**2.4 Restricciones del Proyecto **

Además de los requerimientos funcionales, el sistema deberá respetar las restricciones técnicas y operacionales definidas para LogiTech. 

**RP-01. Arquitectura Web/Cloud** 

El sistema debe utilizar una arquitectura Cliente/Servidor basada en un entorno Web sobre infraestructura Cloud. 

Esta condición permite el acceso desde los diferentes dispositivos utilizados por los trabajadores, incluyendo usuarios que se encuentren fuera de las instalaciones de la empresa. 

**RP-02. Concurrencia **

La base de datos debe soportar al menos 50 operaciones simultáneas sin generar bloqueos de lectura. 

Esta restricción debe considerarse durante la selección y evaluación técnica de la solución comercial. 

**RP-03. Control de acceso basado en roles** 

El acceso al sistema debe utilizar autenticación y autorización basada en roles (RBAC), considerando los distintos permisos requeridos por Bodega, Ventas y Gerencia. 

**RP-04. Auditoría de inventario** 

Todo cambio realizado sobre el inventario debe registrar como mínimo el usuario responsable y la fecha y hora en que se realizó la operación. 

Esta condición permite mantener trazabilidad sobre las modificaciones del stock. 

**RP-05. Entorno de operación de Bodega** 

Los Operarios de Bodega utilizarán tablets robustas de 8 pulgadas y lectores de códigos de barras Bluetooth. 

La solución seleccionada debe ser compatible con este entorno de trabajo. 

**3. Matriz Trade-Off: Adquisición Comercial (Off-The-Shelf) vs. Desarrollo In-House** 

Para determinar la alternativa más conveniente para LogiTech Solutions se comparan dos posibilidades: 

Adquisición de una solución ERP/CRM comercial. 

Desarrollo de una solución propia In-House. 

La evaluación considera los cinco criterios definidos para el proyecto: Costo Total de Propiedad, Ajuste Funcional, Flexibilidad y Escalabilidad, Soporte y Viabilidad, y Tiempo de Puesta en Marcha. 

Para facilitar la comparación se utiliza una escala de evaluación de 1 a 5: 

1: Muy desfavorable. 

2: Desfavorable. 

3: Aceptable. 

4: Favorable. 

5: Muy favorable. 

Las ponderaciones utilizadas corresponden a una valoración propuesta por el equipo de acuerdo con las necesidades actuales de LogiTech. 

**3.1 Costo Total de Propiedad (TCO) **

Ponderación: 20%. 

Sistema Comercial — Evaluación: 3/5 

La adquisición de un sistema comercial implica costos asociados al licenciamiento, implementación, configuración, capacitación, soporte y posibles integraciones. 

Su ventaja consiste en que gran parte de la solución ya se encuentra desarrollada, evitando asumir internamente todo el costo de construcción y mantenimiento del software. 

El costo definitivo deberá ser determinado posteriormente mediante cotizaciones de proveedores. 

Desarrollo In-House — Evaluación: 2/5 

El desarrollo propio requiere considerar análisis, diseño, programación, pruebas, infraestructura, capacitación y mantenimiento permanente de la solución. 

Además, LogiTech deberá disponer de personal especializado o contratar servicios externos durante el ciclo de vida del sistema. 

No es posible determinar un valor monetario definitivo para ninguna alternativa debido a que el caso no establece presupuesto ni cotizaciones. 

**3.2 Ajuste Funcional **

Ponderación: 25%. 

Sistema Comercial — Evaluación: 4/5 

Una solución ERP/CRM puede incorporar funcionalidades previamente desarrolladas para ventas, clientes, inventario, despacho y reportería. 

Sin embargo, el nivel exacto de cobertura dependerá del producto finalmente evaluado. 

Por esta razón, antes de seleccionar un proveedor deberá comprobarse que la solución cubra todos los requerimientos clasificados como Critical o que estos puedan resolverse mediante configuración o integración. 

No se establece actualmente un porcentaje de cobertura debido a que todavía no se ha seleccionado ni evaluado un producto específico. 

Desarrollo In-House — Evaluación: 5/5 

Una solución desarrollada a medida presenta un alto potencial de ajuste funcional, debido a que puede diseñarse directamente sobre los procesos y reglas de negocio de LogiTech. 

Su principal desventaja corresponde al mayor esfuerzo necesario para diseñar, construir, probar y mantener cada funcionalidad. 

**3.3 Flexibilidad y Escalabilidad **

Ponderación: 15%. 

Sistema Comercial — Evaluación: 3/5 

La flexibilidad dependerá de las posibilidades de configuración, módulos disponibles y mecanismos de integración que entregue el producto seleccionado. 

Los cambios futuros también pueden quedar condicionados por las capacidades y decisiones del proveedor. 

Desarrollo In-House — Evaluación: 5/5 

El desarrollo propio entrega un mayor nivel de control sobre la arquitectura y permite adaptar directamente el software a nuevas necesidades de la empresa. 

Sin embargo, cada modificación deberá ser diseñada, desarrollada, probada y mantenida por el equipo responsable de la solución. 

**3.4 Viabilidad y Soporte del Proveedor **

Ponderación: 15%. 

Sistema Comercial — Evaluación: 4/5 

Una solución comercial puede disponer de soporte especializado, actualizaciones y acuerdos de nivel de servicio proporcionados por el proveedor. 

La evaluación definitiva deberá considerar la estabilidad del proveedor, condiciones de soporte, tiempos de respuesta, continuidad del producto y condiciones contractuales. 

Desarrollo In-House — Evaluación: 3/5 

En una solución propia, la continuidad depende principalmente de la disponibilidad y capacidades del equipo responsable del desarrollo. 

LogiTech deberá disponer de personal interno especializado o mantener contratos externos de soporte para asegurar el funcionamiento y evolución del sistema. 

**3.5 Tiempo de Puesta en Marcha **

Ponderación: 25%. 

Sistema Comercial — Evaluación: 5/5 

Una solución comercial presenta una ventaja debido a que gran parte de sus funcionalidades ya se encuentran desarrolladas. 

El trabajo se concentra principalmente en evaluación, configuración, integración, migración de información, pruebas y capacitación. 

Desarrollo In-House — Evaluación: 2/5 

El desarrollo propio requiere completar el proceso de análisis, diseño, construcción, pruebas e implementación antes de disponer de una solución suficientemente estable. 

Debido al crecimiento experimentado por LogiTech y a los problemas operacionales actuales, el tiempo necesario para disponer de una solución constituye un criterio de alta importancia. 

**3.6 Resultado de la evaluación **

Aplicando las ponderaciones definidas se obtienen los siguientes resultados: 

Sistema Comercial 

TCO: 3 × 20% = 0,60. 

Ajuste funcional: 4 × 25% = 1,00. 

Flexibilidad y escalabilidad: 3 × 15% = 0,45. 

Soporte y viabilidad: 4 × 15% = 0,60. 

Tiempo de puesta en marcha: 5 × 25% = 1,25. 

Resultado total: 3,90 / 5. 

Desarrollo In-House 

TCO: 2 × 20% = 0,40. 

Ajuste funcional: 5 × 25% = 1,25. 

Flexibilidad y escalabilidad: 5 × 15% = 0,75. 

Soporte y viabilidad: 3 × 15% = 0,45. 

Tiempo de puesta en marcha: 2 × 25% = 0,50. 

Resultado total: 3,35 / 5. 

 

**3.7 Alternativa recomendada** 

De acuerdo con el análisis realizado, se selecciona la adquisición de un sistema comercial ERP/CRM configurable como alternativa para LogiTech Solutions S.A. 

La decisión se fundamenta principalmente en la necesidad de disponer de una solución en un menor tiempo, reducir la carga asociada al desarrollo completo de un sistema desde cero y contar con funcionalidades empresariales previamente implementadas y mantenidas. 

Esta decisión también responde al crecimiento del 300% experimentado por LogiTech y a los problemas operacionales existentes, debido a que la empresa requiere mejorar sus procesos actuales sin asumir los tiempos y riesgos asociados a la construcción completa de una plataforma propia. 

El desarrollo In-House presenta ventajas importantes en ajuste funcional y flexibilidad; sin embargo, requiere un mayor esfuerzo de construcción y mantenimiento interno. 

La adquisición de un sistema comercial no implica seleccionar inmediatamente un producto determinado. La solución definitiva deberá ser evaluada de acuerdo con los requerimientos Critical definidos para LogiTech, sus posibilidades de integración, condiciones de soporte y costo total de propiedad. 

**4. Análisis de Impacto en el Ciclo de Vida del Software (ISO/IEC 25010 & ISO 9001) **

**A. Estrategia de Mantenimiento **

**Escala de prioridades**

**Critica**
Criterio: Sistema totalmente caído o funcionalidad principal bloqueada sin alternativa manual. 

Ejemplo: Incapacidad total de descontar stock desde las tablets de Bodega o caída del servidor de base de datos. 


**Alta**
Criterio: Funcionalidad clave fallando, pero existe un procedimiento alternativo temporal.

Ejemplo: El módulo de ventas no genera el PDF de cotización, pero permite ver el resumen en pantalla.  

**Media/Baja**
Criterio:Fallas de formato, errores tipográficos o defectos estéticos menores en la interfaz (UI). 

Ejemplo: Error de alineación en un botón del Dashboard Gerencial o etiqueta mal escrita en reporte. 

**Mantenimiento Correctivo: **
 

**Detección y reporte:** Captura automática de excepciones o reporte directo del usuario mediante tiques. 

**Asignación:** Asignar nivel de severidad por el administrador o encargado. 

**Recolección:** Recolectar información para encontrar la falla y reproducir diferentes soluciones. 

**Despliegue:** Aplicación del parche de código, ejecución de pruebas y despliegue en producción. 

**Mantenimiento Adaptativo:**

**Normas tributarias y fiscal:** 

Actualizaciones en la integración con el Servicio de Impuestos Internos (SII) o entidades reguladoras para la emisión de guías de despacho o facturación 

**Plataformas hardware y operativas: **

Actualización de módulos obsoletos y sistemas descontinuados. 

**Infraestructura (Base de datos o servidores):** 

Migración de versión mayor en la base de datos. 

Parches de seguridad a nivel de sistema operativo o servidor web. 

**Procedimiento de ejecución:** 

Planificación Semestral: Evaluación de la hoja de ruta tecnológica y legal dos veces al año. 

Ventanas de Mantenimiento: Los despliegues adaptativos se realizarán fuera del horario de alta transaccionalidad de LogiTech (ej. domingos de 02:00 a 05:00 AM). 

**Mantenimiento Evolutivo:**  

**Escalabilidad Analítica:** El Dashboard inicial  evolucionará para incorporar analítica predictiva. 

Algoritmos de Proyección de Demanda: Calcular cuándo se agotará un SKU basándose en el historial de ventas para sugerir compras a proveedores. 

**Análisis de Margen por Cliente/Producto:** Visualización en tiempo real de cuáles productos B2B generan mayor rentabilidad y qué clientes tienen mayor morosidad. 

**Alertas Personalizadas:** Notificaciones push/email automáticas para la gerencia cuando un KPI crítico (ej. 
10%
10
%
 
 de órdenes atrasadas) entre en zona roja. 

**B. Vulnerabilidad y Dependencia (Vendor Lock-in) ** 

La adquisición de un sistema comercial genera dependencia tecnológica respecto del proveedor en aspectos como licenciamiento, soporte, actualizaciones, continuidad del producto e integraciones. 

Para controlar esta dependencia se establecen los siguientes requisitos: 

Acceso y exportación de los datos pertenecientes a LogiTech. 

Documentación de las interfaces e integraciones utilizadas. 

Acuerdo de Nivel de Servicio para soporte técnico. 

Mecanismos de respaldo y recuperación de información. 

Condiciones de continuidad del servicio. 

Condiciones de salida y migración en caso de reemplazo del proveedor. 

Estas medidas reducen el impacto asociado a cambios en las condiciones comerciales, interrupciones del servicio o sustitución futura de la plataforma. 

**C. Gestión de Calidad y Calificación de Proveedores (ISO 9001)**  

La norma ISO 9001 la utilizamos como marco de control de calidad para asegurar que la solución adquirida y los servicios entregados por el proveedor cumplan con los requisitos definidos por LogiTech. Su aplicación nos permite establecer criterios de evaluación, verificar los entregables y mantener un registro de los resultados obtenidos durante el proceso de aceptación. 

Bajo este control de calidad, ningún módulo o entregable se considera aceptado sin verificar previamente su cumplimiento mediante Pruebas de Aceptación de Usuario (UAT) y criterios de aceptación definidos para el sistema. 

LogiTech mantendrá control sobre la selección, evaluación y seguimiento del proveedor durante todo el ciclo de vida de la solución. 

Selección del proveedor 

La evaluación debe considerar: 

Cumplimiento del 100 % de los requerimientos Critical. 

Compatibilidad con la arquitectura Web/Cloud. 

Cumplimiento de los requerimientos de seguridad y auditoría. 

Capacidad de integración. 

Condiciones de soporte. 

Acuerdo de Nivel de Servicio. 

Capacidad de migración de los datos existentes. 

Continuidad y actualización del producto. 

**Inspección y aceptación**

Antes de la puesta en producción, la solución debe superar pruebas de aceptación que verifiquen el cumplimiento de los requerimientos definidos. 

Las pruebas deben incluir: 

- Validación de disponibilidad de stock. 
- Validación del límite de crédito. 
- Generación de Orden de Venta. 
- Reserva de stock. 
- Picking mediante escaneo. 
- Actualización del inventario. 
- Gestión del despacho. 
- Control de acceso mediante roles. 
- Registro de auditoría de movimientos de stock. 
- Integridad de los datos migrados. 

La solución se considera aceptada únicamente después de verificar el cumplimiento de los requisitos establecidos. 

**Seguimiento del proveedor**

Durante la operación del sistema se mantendrá registro del desempeño del proveedor, considerando: 

- Cumplimiento de los niveles de servicio contratados. 
- Tiempo de respuesta ante incidentes. 
- Resolución de fallas. 
- Disponibilidad del servicio. 
- Entrega de actualizaciones. 
- Cumplimiento de las condiciones contractuales. 

La evaluación periódica permite verificar que el proveedor mantenga la capacidad técnica y operativa necesaria para dar continuidad a la solución.

** FASE III: Arquitectura, Modelado de Datos y Especificaciones Técnicas **

Para la solución propuesta para LogiTech Solutions S.A. se plantea una arquitectura Cliente/Servidor basada en un entorno Web/Cloud y organizada mediante una arquitectura lógica de tres capas: Presentación, Lógica de Negocio y Datos. 

Esta estructura permite separar las interfaces utilizadas por los distintos perfiles de usuario de los procesos internos del sistema y del almacenamiento de la información. De esta manera, cada capa cumple una responsabilidad específica y puede evolucionar sin afectar directamente al resto de la solución.

**Capa de Presentación:** corresponde a las interfaces mediante las cuales interactúan los usuarios. Se consideran interfaces diferenciadas para Operarios de Bodega, Ejecutivos de Ventas y Gerencia General, adaptadas a los dispositivos y tareas correspondientes a cada perfil. 

**Capa de Lógica de Negocio:** concentra los principales procesos y reglas operacionales de LogiTech, incluyendo gestión de ventas, validación de stock, validación del límite de crédito, generación de órdenes de venta, reserva de inventario, picking, despacho y facturación. 

**Capa de Datos:** corresponde al sistema de almacenamiento centralizado mediante un motor de base de datos relacional (RDBMS), encargado de administrar información de clientes, productos, inventario, ventas, órdenes y demás registros necesarios para la operación. 

La comunicación entre estas capas permite que una acción realizada desde las interfaces de usuario sea procesada por las reglas de negocio correspondientes y posteriormente consulte o actualice la información almacenada en la base de datos. 

**Relación entre las capas**

Las tres capas se comunican de manera secuencial para ejecutar las operaciones del sistema. La Capa de Presentación recibe las acciones realizadas por los usuarios de Bodega, Ventas y Gerencia y las envía a la Capa de Lógica de Negocio, donde se aplican las reglas y validaciones correspondientes. Cuando una operación requiere consultar o modificar información, la lógica accede a la Capa de Datos, donde se encuentra la base de datos centralizada. Posteriormente, el resultado de la operación retorna hacia la Capa de Presentación para ser mostrado al usuario. Por ejemplo, al generar una venta, el sistema recibe la solicitud desde la interfaz de Ventas, valida el stock y el límite de crédito en la lógica de negocio, consulta los datos necesarios en la base de datos y finalmente informa si la Orden de Venta puede ser aprobada.

**Figura 1. Arquitectura lógica propuesta para LogiTech Solutions S.A.**
[DRAW.IO - Arquitectura Lógica](https://drive.google.com/file/d/1vQ04kLaO_hUTE4bAZMDEnC9KGTOv_i5q/view?usp=sharing)

**6. Auditoría Legada e Identificación de Entidades Candidatas**

Se realizó una revisión preliminar del archivo adjunto _LogiTech_Legacy_Enterprise_Data_2026.xlsx_, el cual contiene información relacionada con productos, clientes, ventas históricas y órdenes de compra. El análisis permitió identificar problemas de estructura, consistencia y redundancia que deben ser corregidos durante la transición hacia una base de datos relacional. 

A partir de los datos existentes se identificaron las principales entidades candidatas del nuevo sistema y las relaciones necesarias para evitar duplicidad de información y mantener la integridad de los datos.

**6.1 Entidades candidatas principales**

A partir de las cuatro hojas presentes en el documento Excel se identifican preliminarmente las siguientes entidades: 

**CLIENTE:** almacenará los antecedentes comerciales y de contacto de cada cliente, incluyendo RUT, razón social, crédito autorizado, deuda y estado de cuenta. 

**PRODUCTO:** representará el catálogo de productos identificado mediante un SKU único e incluirá descripción, categoría, precio, costo y estado. 

**BODEGA:** permitirá identificar de manera única las distintas ubicaciones desde las cuales se administra y despacha inventario. 

**INVENTARIO_BODEGA:** permitirá registrar la cantidad disponible de cada producto en cada bodega, evitando almacenar múltiples cantidades dentro de un mismo campo. 

**DOCUMENTO_VENTA:** contendrá los antecedentes generales de cada operación de venta, tales como folio, fecha, cliente, ejecutivo responsable y estado. 

**DETALLE_VENTA:** almacenará los productos incluidos en cada documento de venta, junto con su cantidad, descuento y monto correspondiente. 

**EMPLEADO/EJECUTIVO:** permitirá registrar de forma independiente a los trabajadores responsables de las operaciones de venta. 

**PROVEEDOR:** almacenará los antecedentes de las empresas proveedoras de productos. 

**ORDEN_COMPRA:** representará las solicitudes de compra realizadas a los proveedores, incluyendo fecha, estado, proveedor y bodega de destino. 

**DETALLE_ORDEN_COMPRA:** permitirá registrar los productos y cantidades asociados a cada orden de compra. 

Esta separación busca reemplazar la estructura actual basada en información repetida o combinada dentro de las hojas de cálculo por entidades independientes relacionadas mediante identificadores.

**6.2 Problemas identificados en los datos legados**

La inspección del archivo _LogiTech_Legacy_Enterprise_Data_2026.xlsx_ permitió identificar diferentes problemas relacionados con la normalización, consistencia e integridad de los datos. Estos hallazgos evidencian la necesidad de migrar la información hacia un modelo relacional estructurado, aplicando restricciones que permitan reducir la redundancia, estandarizar los datos y mantener relaciones válidas entre las distintas entidades.

**Problema 1 — Stock de múltiples bodegas almacenado en una sola celda **

El campo _Stock_Distribuido_Texto_ almacena en una misma celda las existencias correspondientes a diferentes bodegas, impidiendo tratar cada ubicación y cantidad como datos independientes. 

_Evidencia:_ Central: 45 | Norte: 10 | Sur: 0.

**Problema 2 — Múltiples datos de contacto en una misma celda **

Algunos clientes poseen varios teléfonos o correos electrónicos almacenados dentro de un único campo, lo que dificulta su tratamiento individual y vulnera el principio de atomicidad de los datos. 

_Evidencia:_ Juan Perez: +56912345678 / 22334455 y contacto@techstore.cl pagos@techstore.cl.

**Problema 3 — Formatos inconsistentes para los precios **

Los precios de los productos se encuentran registrados utilizando distintos formatos, mezclando símbolos monetarios, texto y valores numéricos. 

_Evidencia:_ existen valores como $ 120.000 CLP, 45000, $42.000 y 25000 CLP.

**Problema 4 — Formatos inconsistentes en el RUT de los clientes**

Los identificadores de clientes no siguen un formato único, encontrándose RUT con puntos, sin puntos e incluso registros sin un RUT válido. Esto dificulta utilizar este dato como identificador único del cliente. 

_Evidencia:_ 76123456-7, 77.987.654-3, 761234567 y Sin RUT.

**Problema 5 — Ventas asociadas a clientes inexistentes**

El histórico de ventas contiene operaciones asociadas a identificadores que no se encuentran registrados en la cartera de clientes. Esto evidencia la ausencia de controles de integridad referencial. 

_Evidencia:_ existen ventas asociadas al RUT 99.999.999-9, el cual no se encuentra registrado en CARTERA_CLIENTES.

**Problema 6 — Ventas asociadas a productos inexistentes**

Se identificaron ventas que hacen referencia a códigos de productos que no existen dentro del maestro oficial de productos. 

_Evidencia:_ el histórico registra el código SKU-DESCONOCIDO-99, que no se encuentra registrado en MAESTRO_PRODUCTOS.

**Problema 7 — Fechas almacenadas con formatos diferentes**

Las fechas de las operaciones no mantienen una representación uniforme, lo que puede provocar dificultades durante su procesamiento, búsqueda y ordenamiento. 

_Evidencia:_ se utilizan formatos como 2026-07-01, 02/07/2026 y 05-Jul-2026.

**Problema 8 — Ejecutivo y canal de venta combinados**

El campo destinado al ejecutivo contiene en algunos registros tanto el nombre del trabajador como el canal de atención, mientras que en otros solamente registra su nombre. 

_Evidencia:_ Ana Torres (Ventas B2B) y Ana Torres corresponden al mismo ejecutivo, pero se encuentran representados de forma diferente.

**Problema 9 — Datos del proveedor combinados en un mismo atributo**

Los datos del proveedor presentan diferentes estructuras, almacenando en algunos casos su nombre junto con el RUT y en otros únicamente su razón social. 

_Evidencia:_ TechData Chile SpA (RUT: 76.888.999-1) y TechData Chile SpA.

**Problema 10 — Existencias negativas de inventario**

Se identifican valores negativos de stock dentro del maestro de productos, lo que evidencia la falta de reglas de validación sobre las cantidades registradas. 

_Evidencia:_ para el producto LOGI-003 se registra Central: -4 | Norte: 20 | Sur: 15.

Los problemas identificados deberán ser considerados durante el diseño del nuevo modelo de datos. La utilización de claves primarias y foráneas, restricciones Unique y Not Null, tipos de datos definidos y reglas de validación permitirá mejorar la consistencia e integridad de la información almacenada. 

**6.3 Relaciones preliminares entre entidades**

A partir de las entidades identificadas se establecen preliminarmente las siguientes relaciones para el futuro modelo de datos: 

- **CLIENTE 1:N DOCUMENTO_VENTA:** Un cliente puede tener múltiples documentos de venta. 
- **EMPLEADO/EJECUTIVO 1:N DOCUMENTO_VENTA:** Un ejecutivo puede gestionar múltiples ventas. 
- **DOCUMENTO_VENTA 1:N DETALLE_VENTA:** Una venta puede contener uno o varios productos. 
- **PRODUCTO 1:N DETALLE_VENTA:** Un producto puede aparecer en diferentes ventas. 
- **PROVEEDOR 1:N ORDEN_COMPRA:** Un proveedor puede recibir múltiples órdenes de compra. 
- **BODEGA 1:N ORDEN_COMPRA:** Una bodega puede recibir múltiples órdenes de compra. 
- **ORDEN_COMPRA 1:N DETALLE_ORDEN_COMPRA:** Una orden puede contener uno o varios productos. 
- **PRODUCTO 1:N DETALLE_ORDEN_COMPRA:** Un producto puede aparecer en diferentes órdenes de compra.

También se identifican relaciones N:M (muchos a muchos) que deberán resolverse mediante entidades intermedias. La relación entre **PRODUCTO** y **BODEGA **será gestionada mediante **INVENTARIO_BODEGA**, permitiendo registrar el stock de cada producto en cada ubicación. De manera similar, **DETALLE_VENTA** permitirá relacionar ventas con productos y **DETALLE_ORDEN_COMPRA** relacionará las órdenes de compra con los productos solicitados.

Estas relaciones servirán como base para la construcción posterior del modelo entidad-relación y del modelo lógico de la base de datos.

**7. Especificaciones Técnicas y Requerimientos No Funcionales (RNF)**

Los requerimientos no funcionales permiten establecer condiciones técnicas y de calidad que deberá cumplir la solución propuesta para LogiTech Solutions S.A. A diferencia de los requerimientos funcionales, estos no describen directamente una operación del negocio, sino las condiciones bajo las cuales el sistema debe funcionar de manera segura, eficiente y adecuada para sus usuarios. 

A partir de las especificaciones entregadas para el proyecto, se consideran los siguientes pilares: **seguridad y control de acceso, rendimiento y concurrencia, y ergonomía y usabilidad.**

**7.1 Seguridad y Control de Acceso**

El acceso al sistema deberá realizarse mediante autenticación de usuarios y un esquema de control basado en roles (RBAC), permitiendo que cada perfil acceda únicamente a las funcionalidades necesarias para cumplir sus tareas. 

Se consideran inicialmente tres roles principales: **Operario de Bodega, Ejecutivo de Ventas y Gerencia General.**

- Funcionalidad: Visualizar órdenes pendientes - Bodega (SÍ) Ventas (SÍ) Gerencia (SÍ)
- Funcionalidad: Realizar picking y actualizar inventario - Bodega (SÍ) Ventas (NO) Gerencia (NO)
- Funcionalidad: Registrar y consultar clientes - Bodega (NO) Ventas (SÍ) Gerencia (NO)
- Funcionalidad: Crear cotizaciones y órdenes de venta - Bodega (NO) Ventas (SÍ) Gerencia (NO)
- Funcionalidad: Consultar disponibilidad de stock - Bodega (SÍ) Ventas (SÍ) Gerencia (SÍ)
- Funcionalidad: Consultar límite de crédito - Bodega (NO) Ventas (SÍ) Gerencia (SÍ)
- Funcionalidad: Visualizar dashboard e indicadores - Bodega (NO) Ventas (NO) Gerencia (SÍ)
- Funcionalidad: Exportar reportes a PDF - Bodega (NO) Ventas (NO) Gerencia (SÍ)

La asignación de permisos busca aplicar el principio de acceso según responsabilidad, evitando que un usuario pueda ejecutar operaciones que no corresponden a su función dentro de la organización. 

Además, todo cambio realizado sobre el inventario deberá quedar registrado mediante auditoría, identificando como mínimo al usuario responsable, la acción realizada, la fecha y hora de la operación, el producto y cantidad afectada como el estado de inventario. Esto permitirá mantener trazabilidad sobre las operaciones realizadas y facilitar la detección de errores o modificaciones no autorizadas. 

**7.2 Rendimiento y Concurrencia**

El sistema deberá mantener un nivel de rendimiento adecuado incluso cuando distintos usuarios se encuentren utilizando la plataforma simultáneamente. 

Como parámetros iniciales se establecen los siguientes requisitos: 

- **Tiempo de respuesta:** las consultas y operaciones habituales del sistema deberán responder en un tiempo inferior a 2 segundos, considerando acciones como búsqueda de clientes, consulta de productos, disponibilidad de stock y visualización de órdenes. 

- **Concurrencia:** la solución deberá soportar como mínimo 50 usuarios concurrentes, manteniendo disponibles las operaciones de consulta y evitando bloqueos de lectura. 

- **Consistencia transaccional:** las operaciones que modifiquen información crítica, especialmente inventario, ventas y órdenes, deberán ejecutarse de manera controlada para evitar inconsistencias cuando varios usuarios interactúen simultáneamente con los mismos datos. 

Estos parámetros deberán ser considerados durante la evaluación técnica de la solución comercial y posteriormente validados mediante pruebas de rendimiento antes de su puesta en producción.

**7.3 Ergonomía y Usabilidad**

Las interfaces del sistema deberán adaptarse a las características del dispositivo, entorno de trabajo y tareas realizadas por cada perfil de usuario. 

- **Operario de bodega:** Interfaz para tablet con botones grandes, alto contraste, mínimo ingreso manual y uso de lector de códigos de barras. 
- **Ejecutivo de ventas:** Interfaz para PC con tablas y grillas, atajos de teclado y acceso rápido a clientes, stock, cotizaciones y órdenes. 
- **Gerencia general:** Interfaz adaptable a laptop y smartphone, con dashboards, gráficos, KPIs, alertas de stock crítico y exportación a PDF. 

De esta manera, cada perfil contará con una interfaz acorde con sus necesidades operativas, evitando utilizar un mismo diseño para usuarios que realizan tareas y utilizan dispositivos diferentes.

**Anexos y Evidencias del Proyecto **

Como respaldo del trabajo desarrollado durante la primera etapa del proyecto, se incorporan a continuación los accesos a las herramientas utilizadas para la gestión, documentación y modelado de la solución propuesta para LogiTech Solutions S.A. Estos recursos permiten evidenciar el trabajo colaborativo del equipo y mantener trazabilidad sobre los avances realizados.

Gestión del proyecto – Trello: 
[TRELLO - GESTIÓN DEL PROYECTO LOGITECH](https://trello.com/invite/b/6a7f59e45637e1b51af6b466/ATTI0faa3473216a223b432a31454e37db1cACF59911/logitech-solutions)

Documentación técnica – GitHub Wiki: 
[GITHUB WIKI - LOGITECH](https://github.com/kev-Ig/LogiTech-Sistema) 

Modelado y arquitectura – Draw.io: 
[DRAW.IO - LOGITECH](https://drive.google.com/file/d/1vQ04kLaO_hUTE4bAZMDEnC9KGTOv_i5q/view?usp=sharing) 

Documentación – Word: 
[DOCUMENTACION_PROYECTO_ESCALABLE.docx](https://correoaiep-my.sharepoint.com/:w:/g/personal/uriel_cumana_correoaiep_cl/IQAsT0sDQEHxTosAsZNNtUyhAeDXjlJ6mFFUER4Eg0xOEKM?e=tpzHzG)

Estos recursos serán actualizados progresivamente durante las siguientes etapas del proyecto, permitiendo mantener centralizada la documentación, el seguimiento de actividades y los modelos técnicos desarrollados por el equipo. 