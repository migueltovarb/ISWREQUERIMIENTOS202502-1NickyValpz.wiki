# **1.1 propósito**
# El propósito principal es definir con el mayor nivel de detalle posible todos los requerimientos necesarios para el correcto desarrollo, implementación y validación del sistema.

La Plataforma de Pedidos para un Restaurante está diseñada para optimizar el proceso de gestión de pedidos, permitiendo que los clientes realicen órdenes en línea, personalicen sus platos, realicen pagos digitales y reciban notificaciones sobre el estado de sus pedidos.
A su vez, el sistema busca mejorar la eficiencia operativa del restaurante, ofreciendo herramientas para la administración de productos del menú, la gestión de pedidos activos y la comunicación entre cocina, repartidores y clientes.

El presente documento define los requerimientos que permitirán implementar de forma ordenada las funcionalidades del sistema, desde el registro de usuarios, el control de pedidos, la gestión de productos, hasta las notificaciones automáticas y reportes administrativos. 

# **1.2 Convenciones del Documento**

Este documento de especificación de requerimientos de software (SRS) se redacta siguiendo la estructura estándar IEEE 830, adaptada al contexto del sistema de pedidos para un restaurante.
Cada requerimiento y cada historia de usuario está identificado mediante un código único bajo la siguiente nomenclatura:

RF### → Requerimiento Funcional (Ejemplo: RF001)

RNF### → Requerimiento No Funcional (Ejemplo: RNF001)

HU### → Historia de Usuario (Ejemplo: HU001)

Convenciones tipográficas y estructurales

Los títulos y subtítulos se presentan en negrita con numeración jerárquica (1.1, 1.2, 1.3, etc.).

Las acciones del sistema se redactan en modo imperativo, por ejemplo: “El sistema debe permitir…”.

Las tablas, figuras y diagramas UML siguen una numeración secuencial, por ejemplo: Tabla 2.1 o Figura 3.1.

Los requerimientos heredados de alto nivel mantienen su prioridad en los subniveles de detalle.

Las interfaces de usuario se describen posteriormente con referencias a diseños de interfaz web y móvil.

Este documento también incluirá diagramas UML, modelos de datos, el diagrama de contexto, las historias de usuario y el plan de pruebas que permitirán validar los requerimientos definidos.

# **1.3 Público objetivo y sugerencias de lectura**

El documento está dirigido principalmente al docente encargado del curso de Ingeniería de Requisitos, del programa Ingeniería de Software, con el propósito de evidenciar la aplicación práctica de los conocimientos adquiridos en el curso mediante el desarrollo de un caso real.

Además, está orientado a los siguientes grupos de lectores:

Desarrolladores de software: para comprender y aplicar los requerimientos definidos en el desarrollo del sistema.

Diseñadores de interfaz y UX: para guiar la estructura visual y de navegación de la plataforma.

Probadores (QA/Testers): para elaborar los casos de prueba basados en los requerimientos y verificar el cumplimiento de las funcionalidades.

Personal administrativo del restaurante: para entender las funcionalidades y procesos automatizados que facilitarán su gestión.

Clientes o usuarios finales: para conocer los servicios disponibles en la plataforma y sus beneficios.

Sugerencia de lectura

Se recomienda iniciar con la sección 1 (Introducción) para conocer el propósito y alcance general del sistema.
Posteriormente, continuar con la sección 2 (Descripción General) donde se detalla el contexto, los actores y el entorno del sistema.
Los desarrolladores y testers deberán prestar especial atención a la sección 4 (Características del Sistema), donde se especifican los requerimientos funcionales detallados como historias de usuario, y a la sección 5 (Requerimientos No Funcionales) donde se aborda la seguridad, usabilidad, rendimiento y disponibilidad del sistema.

# **1.4 Alcance del Producto**

La Plataforma de Pedidos para un Restaurante tiene como objetivo principal automatizar y optimizar la gestión integral de pedidos dentro de un entorno gastronómico, integrando la experiencia del cliente con las operaciones internas del restaurante.

El sistema permitirá:

A los clientes, realizar pedidos en línea desde la página web o aplicación móvil, personalizar sus órdenes, elegir método de pago, recibir notificaciones automáticas y consultar el estado de su pedido en tiempo real.

A los administradores, gestionar el menú (crear, editar o eliminar productos), controlar el flujo de pedidos, revisar reportes de ventas y administrar usuarios.

A los cocineros y repartidores, recibir notificaciones de nuevos pedidos, actualizar su estado (en preparación, listo, entregado) y optimizar los tiempos de respuesta.

Objetivos específicos

Mejorar la experiencia del usuario en el proceso de pedido y entrega.

Minimizar los errores de comunicación entre clientes, cocina y administración.

Implementar reportes automáticos de pedidos y ventas.

Integrar funcionalidades de notificación y seguimiento del pedido.

Asegurar la estabilidad, seguridad y facilidad de uso del sistema.

El sistema contará con interfaces web y móviles, conectadas a una base de datos centralizada, para garantizar la disponibilidad continua del servicio y una experiencia de usuario fluida, eficiente y moderna.

# **1.5 Referencias**

Material de apoyo del momento 1, con los nombres “Bloque 4” y “Bloque 5”, dentro del campus virtual de la Universidad Cooperativa de Colombia (UCC), asignatura Ingeniería de Requisitos.

Material de apoyo del Momento 2, con los nombres “Bloque 6”, “Diagrama de Contexto” e “Historias de Usuario” dentro del mismo campus virtual.
Estándar IEEE 830-1998 — Recomendaciones para la especificación de requerimientos de software.

Guía de diseño Bootstrap 5, para los lineamientos de estilo visual.
Repositorio del proyecto en GitHub, donde se alojan los archivos de código fuente, documentación y diagramas del sistema.