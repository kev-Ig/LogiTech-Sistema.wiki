**Documento Técnico de Arquitectura y Estrategia de Diseño — LogiTech Solutions S.A.****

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

