# Introducción al Proyecto Metadata Management & Explorer (MDX)

La spin-off de la Universidad de Castilla-La Mancha (UCLM), especializada en proyectos de análisis y gestión de datos, está actualmente involucrada en una serie de iniciativas de consultoría orientadas a ayudar a las organizaciones a enfrentar y superar los desafíos relacionados con el uso efectivo de los datos. En estos proyectos, uno de los primeros objetivos consiste en crear un mapa exhaustivo de los datos y en identificar y estructurar todos los metadatos asociados en tres niveles de abstracción:

1. **Glosario de Negocios**: permite gestionar los términos clave y el lenguaje del negocio para asegurar consistencia y claridad.
2. **Catálogo de Datos**: documenta las fuentes y repositorios de datos, haciendo más accesible y estructurada la localización de la información.
3. **Diccionarios de Datos**: especifican los detalles técnicos y atributos específicos de los modelos de datos.

Uno de sus clientes ha solicitado a la spin-off el despliegue de una herramienta específica para gestionar y mantener estos niveles de metadatos de forma accesible y organizada. Sin embargo, tras revisar el mercado, se encontró que las herramientas disponibles resultan ser muy costosas y exceden el presupuesto del cliente. Como alternativa, la spin-off ha optado por desarrollar una solución ad-hoc que cumpla con la funcionalidad básica necesaria para el cliente, dando lugar al proyecto **Metadata Management & Explorer (MDX)**.

Para llevar a cabo esta iniciativa, la spin-off ha contactado a los profesores de Ingeniería del Software 2 (ISO2) de la UCLM, quienes, conocedores de las competencias y habilidades de sus estudiantes, han decidido involucrar a sus alumnos en el desarrollo de prototipos de esta herramienta. Este proyecto brinda una oportunidad para que los estudiantes contribuyan a un desarrollo real y puedan aplicar conocimientos prácticos en el ámbito de la ingeniería del software, colaborando en un entorno de desarrollo profesional.

## Plan de Desarrollo Unificado (PDU) para MDX

Para gestionar este proyecto, seguiremos un **Plan de Desarrollo Unificado (PDU)**, que garantizará una estructura sólida y organizada a lo largo de las fases de creación y desarrollo del prototipo de MDX. El PDU facilitará la definición de objetivos claros, la identificación de los requisitos funcionales y no funcionales, la priorización de casos de uso, y la planificación iterativa para asegurar una evolución controlada del proyecto. Con el PDU, los estudiantes podrán implementar y validar cada módulo de la herramienta, mientras adaptan el proyecto a las necesidades específicas del cliente, ofreciendo una solución de bajo costo y alta eficiencia para la gestión de metadatos.

Con este enfoque, el proyecto MDX avanzará de forma estructurada, optimizando recursos y asegurando que cada etapa de desarrollo esté alineada con los objetivos del cliente y las capacidades técnicas de los participantes.

Los pasos a abordar son los siguientes:

- 1. **Identificar los RF**
- 2. **Mapear los RF a CDU**
- 3. **Priorizar los CDU según los criterios establecidos**
- 4. **Mapear los CDU a iteraciones según los hitos de cada etapa**
- 5. **Estimar los esfuerxos de las disciplinas (RADIT) en cada CDU**
- 6. **Planificar las secuencias de las iteraciones, según las restricciones e hipótesis de partida**
- 7. **Estimar esfuerzo, coste, duración y fecha final del proyecto**
- 8. **Ejecutar o simular el proyecto de acuerdo al Proceso Software de la empresa**

### Identificar los RF

**RF1.** Elaborar un mapa de activos de datos de la organización
El sistema debe permitir la elaboración de un mapa de los activos de datos de la organización, identificando y clasificando los diferentes tipos de datos y su ubicación.

**RF2.** Documentar los procesos de negocio en los que se usan esos datos
El sistema debe permitir documentar los procesos de negocio que utilizan los diferentes activos de datos, proporcionando información detallada sobre cómo se manejan estos datos en la organización.

**RF3.** Identificar y documentar los requisitos de datos
El sistema debe permitir identificar y documentar los requisitos de datos necesarios para los diferentes procesos de negocio, asegurando que los datos sean adecuados y disponibles.

**RF4.** Identificar quién está implicado en los proyectos de los datos
El sistema debe permitir identificar y documentar las personas o equipos implicados en los proyectos relacionados con los datos, incluyendo responsables y partes interesadas.

**RF5.** Clasificar los datos en categorías tales como confidenciales, no confidenciales, etc.
El sistema debe permitir clasificar los datos según su nivel de confidencialidad, por ejemplo, en categorías como confidenciales, no confidenciales, y otras.

**RF6.** Definir dominios de datos como categorías grandes donde englobar varios conjuntos (por ejemplo, RRHH, contabilidad, operaciones, etc.)
El sistema debe permitir definir dominios de datos, que agrupan grandes categorías de datos relacionados, como Recursos Humanos (RRHH), contabilidad, operaciones, etc.

**RF7.** Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato, con un canal de comunicación entre propietarios y consumidores
El sistema debe permitir compartir datos y gestionar los permisos de acceso y uso de los datos, proporcionando un canal de comunicación entre los propietarios de los datos y los consumidores.

**RF8.** Crear nuevos metadatos de negocio, técnicos y operativos para rellenar esos glosarios, catálogos y diccionarios de datos
El sistema debe permitir la creación de nuevos metadatos de negocio, técnicos y operativos para completar los glosarios, catálogos y diccionarios de datos, mejorando la gestión y comprensión de los mismos.

**RF9.** Disponer de un sistema de solicitud, alertas y avisos sobre los conjuntos de datos de los que somos propietarios o a los que solicitamos acceso
El sistema debe disponer de un sistema de solicitud, alertas y avisos que avise a los usuarios sobre los conjuntos de datos de los que son propietarios o a los que han solicitado acceso.

**RF10.** Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de las conexiones a repositorios de datos con conectores (JDBC, ODBC, etc.)
El sistema debe permitir descubrir datos dentro de las bases de datos de la organización utilizando conexiones a repositorios de datos a través de conectores como JDBC, ODBC, etc.

**RF11.** Describir los datos mediante los metadatos correspondientes a nivel conceptual, lógico y físico
El sistema debe permitir describir los datos utilizando metadatos a nivel conceptual, lógico y físico, proporcionando una visión integral de los mismos.

**RF12.** Describir el ciclo de vida del dato en los sistemas de información de la organización a través del linaje del dato
El sistema debe permitir describir el ciclo de vida del dato, utilizando el linaje del dato para rastrear su origen y transformaciones a través de los sistemas de información de la organización.

**RF13.** Cliente
El sistema debe ser accesible para los usuarios finales a través de una interfaz de cliente.

**RF14.** Servidor
El sistema debe contar con una infraestructura de servidor que gestione los datos y las peticiones de los usuarios.

**RF15.** Multidispositivo
El sistema debe ser accesible desde diferentes dispositivos, garantizando una experiencia de usuario consistente.

**RF16.** Realizar evaluaciones de calidad de datos
El sistema debe permitir realizar evaluaciones de calidad de los datos, asegurando que los datos sean precisos, completos y confiables.

### Mapear los RF  a CDU

#### Glosario de Negocios
El **Glosario de Negocios** permite gestionar los términos clave y el lenguaje del negocio para asegurar consistencia y claridad.

| **Requisito Funcional** | **Nombre**                                         | **Caso de Uso**                           |
|-------------------------|----------------------------------------------------|-------------------------------------------|
| **RF1**: Elaborar un mapa de activos de datos de la organización | Mapa de Activos de Datos                         | CDU 1: Elaborar mapa de activos de datos  |
| **RF2**: Documentar los procesos de negocio en los que se usan esos datos | Documentación de Procesos de Negocio              | CDU 2: Documentar procesos de negocio     |
| **RF3**: Identificar y documentar los requisitos de datos | Identificación y Documentación de Requisitos de Datos | CDU 3: Identificar y documentar requisitos |
| **RF4**: Identificar quién está implicado en los proyectos de los datos | Identificación de Implicados en Proyectos de Datos | CDU 4: Identificar responsables de proyectos |
| **RF5**: Clasificar los datos en categorías tales como confidenciales, no confidenciales, etc. | Clasificación de Datos                           | CDU 5: Clasificar datos                   |

#### Catálogo de Datos
El **Catálogo de Datos** documenta las fuentes y repositorios de datos, haciendo más accesible y estructurada la localización de la información.

| **Requisito Funcional** | **Nombre**                                         | **Caso de Uso**                           |
|-------------------------|----------------------------------------------------|-------------------------------------------|
| **RF6**: Definir dominios de datos como categorías grandes donde englobar varios conjuntos | Definir Dominios de Datos                         | CDU 6: Definir dominios de datos          |
| **RF7**: Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato, con un canal de comunicación entre propietarios y consumidores | Gestión de Permisos de Datos                      | CDU 7: Gestionar permisos de uso de datos |
| **RF8**: Crear nuevos metadatos de negocio, técnicos y operativos para rellenar esos glosarios, catálogos y diccionarios de datos | Creación de Metadatos                             | CDU 8: Crear metadatos de negocio y técnicos |
| **RF9**: Disponer de un sistema de solicitud, alertas y avisos sobre los conjuntos de datos de los que somos propietarios o a los que solicitamos acceso | Sistema de Solicitudes y Alertas                  | CDU 9: Sistema de alertas y avisos        |
| **RF10**: Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de las conexiones a repositorios de datos con conectores (JDBC, ODBC, etc.) | Descubrimiento de Datos en Repositorios           | CDU 10: Descubrir datos en repositorios   |

#### Diccionarios de Datos
El **Diccionario de Datos** especifica los detalles técnicos y atributos específicos de los modelos de datos.

| **Requisito Funcional** | **Nombre**                                         | **Caso de Uso**                           |
|-------------------------|----------------------------------------------------|-------------------------------------------|
| **RF11**: Describir los datos mediante los metadatos correspondientes a nivel conceptual, lógico y físico | Descripción de Datos                             | CDU 11: Describir datos a nivel conceptual, lógico y físico |
| **RF12**: Describir el ciclo de vida del dato en los sistemas de información de la organización a través del linaje del dato | Descripción del Ciclo de Vida del Dato            | CDU 12: Describir ciclo de vida del dato  |

#### Servidor
Este nivel está enfocado en la infraestructura que soporta la gestión de datos y servicios relacionados con el sistema.

| **Requisito Funcional** | **Nombre**                                         | **Caso de Uso**                           |
|-------------------------|----------------------------------------------------|-------------------------------------------|
| **RF13**: Cliente                                               | Acceso Cliente                                 | CDU 13: Cliente                           |
| **RF14**: Servidor                                              | Gestión de Servidor                             | CDU 14: Servidor                          |
| **RF15**: Multidispositivo                                       | Acceso Multidispositivo                          | CDU 15: Multidispositivo                  |
| **RF16**: Realizar evaluaciones de calidad de datos              | Evaluación de Calidad de Datos                   | CDU 16: Realizar evaluaciones de calidad de datos |

---

##### Resumen por Nivel de Abstracción:

1. **Glosario de Negocios**: RF1, RF2, RF3, RF4, RF5
2. **Catálogo de Datos**: RF6, RF7, RF8, RF9, RF10
3. **Diccionarios de Datos**: RF11, RF12
4. **Servidor**: RF13, RF14, RF15, RF16
