# Proyecto Metadata Management & Explorer (MDX)
## 🌐 Introducción
La spin-off de la Universidad de Castilla-La Mancha (UCLM), especializada en proyectos de análisis y gestión de datos, está actualmente involucrada en una serie de iniciativas de consultoría orientadas a ayudar a las organizaciones a enfrentar y superar los desafíos relacionados con el uso efectivo de los datos.

En estos proyectos, uno de los primeros objetivos consiste en crear un mapa exhaustivo de los datos y en identificar y estructurar todos los metadatos asociados en tres niveles de abstracción:

1. **Glosario de Negocios**: permite gestionar los términos clave y el lenguaje del negocio para asegurar consistencia y claridad.
2. **Catálogo de Datos**: documenta las fuentes y repositorios de datos, haciendo más accesible y estructurada la localización de la información.
3. **Diccionarios de Datos**: especifican los detalles técnicos y atributos específicos de los modelos de datos.

Uno de sus clientes ha solicitado a la spin-off el despliegue de una herramienta específica para gestionar y mantener estos niveles de metadatos de forma accesible y organizada. Sin embargo, tras revisar el mercado, se encontró que las herramientas disponibles resultan muy costosas y exceden el presupuesto del cliente. Como alternativa, la spin-off ha optado por desarrollar una solución ad hoc que cumpla con la funcionalidad básica necesaria para el cliente, dando lugar al proyecto **Metadata Management & Explorer (MDX)**.

Para llevar a cabo esta iniciativa, la spin-off ha contactado con los profesores de Ingeniería del Software 2 (ISO2) de la UCLM, quienes, conocedores de las competencias y habilidades de sus estudiantes, han decidido involucrar a sus alumnos en el desarrollo de prototipos de esta herramienta. Este proyecto brinda una oportunidad para que los estudiantes contribuyan a un desarrollo real y puedan aplicar conocimientos prácticos en el ámbito de la ingeniería del software, colaborando en un entorno de desarrollo profesional.

![image](https://github.com/user-attachments/assets/28066674-8706-474a-9714-8ff400ea0ed5)



## Plan de Desarrollo Unificado (PDU) para MDX


Para gestionar este proyecto, seguiremos un Plan de Desarrollo Unificado (PDU), que garantizará una estructura sólida y organizada a lo largo de las fases de creación y desarrollo del prototipo de MDX. El PDU facilitará la definición de objetivos claros, la identificación de los requisitos funcionales y no funcionales, la priorización de casos de uso y la planificación iterativa para asegurar una evolución controlada del proyecto. Con el PDU, los estudiantes podrán implementar y validar cada módulo de la herramienta, mientras adaptan el proyecto a las necesidades específicas del cliente, ofreciendo una solución de bajo coste y alta eficiencia para la gestión de metadatos.

Con este enfoque, el proyecto MDX avanzará de forma estructurada, optimizando recursos y asegurando que cada etapa de desarrollo esté alineada con los objetivos del cliente y las capacidades técnicas de los participantes.


![image](https://github.com/user-attachments/assets/b2a2b0bb-5fbf-490f-b796-47fde06d4b35)

Los pasos a abordar son los siguientes:

- 1. **Identificar los RF**
- 2. **Mapear los RF a CDU**
- 3. **Priorizar los CDU según los criterios establecidos**
- 4. **Mapear los CDU a iteraciones según los hitos de cada etapa**
- 5. **Estimar los esfuerzos de las disciplinas (RADIT) en cada CDU**
- 6. **Planificar las secuencias de las iteraciones, según las restricciones e hipótesis de partida**
- 7. **Estimar esfuerzo, coste, duración y fecha final del proyecto**
- 8. **Ejecutar o simular el proyecto de acuerdo al Proceso Software de la empresa**

### 1. Identificar los RF

* **RF1.** Elaborar un mapa de activos de datos de la organización.  
  El sistema debe permitir la elaboración de un mapa de los activos de datos de la organización, identificando y clasificando los diferentes tipos de datos y su ubicación.

* **RF2.** Documentar los procesos de negocio en los que se usan esos datos.  
  El sistema debe permitir documentar los procesos de negocio que utilizan los diferentes activos de datos, proporcionando información detallada sobre cómo se manejan estos datos en la organización.

* **RF3.** Identificar y documentar los requisitos de datos.  
  El sistema debe permitir identificar y documentar los requisitos de datos necesarios para los diferentes procesos de negocio, asegurando que los datos sean adecuados y disponibles.

* **RF4.** Identificar quién está implicado en los proyectos de los datos.  
  El sistema debe permitir identificar y documentar las personas o equipos implicados en los proyectos relacionados con los datos, incluyendo responsables y partes interesadas.

* **RF5.** Clasificar los datos en categorías tales como confidenciales, no confidenciales, etc.  
  El sistema debe permitir clasificar los datos según su nivel de confidencialidad, por ejemplo, en categorías como confidenciales, no confidenciales, y otras.

* **RF6.** Definir dominios de datos como categorías grandes donde englobar varios conjuntos (por ejemplo, RRHH, contabilidad, operaciones, etc.).  
  El sistema debe permitir definir dominios de datos, que agrupan grandes categorías de datos relacionados, como Recursos Humanos (RRHH), contabilidad, operaciones, etc.

* **RF7.** Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato, con un canal de comunicación entre propietarios y consumidores.  
  El sistema debe permitir compartir datos y gestionar los permisos de acceso y uso de los datos, proporcionando un canal de comunicación entre los propietarios de los datos y los consumidores.

* **RF8.** Crear nuevos metadatos de negocio, técnicos y operativos para rellenar esos glosarios, catálogos y diccionarios de datos.  
  El sistema debe permitir la creación de nuevos metadatos de negocio, técnicos y operativos para completar los glosarios, catálogos y diccionarios de datos, mejorando la gestión y comprensión de los mismos.

* **RF9.** Disponer de un sistema de solicitud, alertas y avisos sobre los conjuntos de datos de los que somos propietarios o a los que solicitamos acceso.  
  El sistema debe disponer de un sistema de solicitud, alertas y avisos que avise a los usuarios sobre los conjuntos de datos de los que son propietarios o a los que han solicitado acceso.

* **RF10.** Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de las conexiones a repositorios de datos con conectores (JDBC, ODBC, etc.).  
  El sistema debe permitir descubrir datos dentro de las bases de datos de la organización utilizando conexiones a repositorios de datos a través de conectores como JDBC, ODBC, etc.

* **RF11.** Describir los datos mediante los metadatos correspondientes a nivel conceptual, lógico y físico.  
  El sistema debe permitir describir los datos utilizando metadatos a nivel conceptual, lógico y físico, proporcionando una visión integral de los mismos.

* **RF12.** Describir el ciclo de vida del dato en los sistemas de información de la organización a través del linaje del dato.  
  El sistema debe permitir describir el ciclo de vida del dato, utilizando el linaje del dato para rastrear su origen y transformaciones a través de los sistemas de información de la organización.

* **RF13.** Cliente.  
  El sistema debe ser accesible para los usuarios finales a través de una interfaz de cliente.

* **RF14.** Servidor.  
  El sistema debe contar con una infraestructura de servidor que gestione los datos y las peticiones de los usuarios.

* **RF15.** Multidispositivo.  
  El sistema debe ser accesible desde diferentes dispositivos, garantizando una experiencia de usuario consistente.

* **RF16.** Realizar evaluaciones de calidad de datos.  
  El sistema debe permitir realizar evaluaciones de calidad de los datos, asegurando que los datos sean precisos, completos y confiables.

##  2. Mapear los RF  a CDU
Por simplicidad haremos 1RF:1CdU.
Cada usuario tiene especificada una serie de funciones:

#### Propietarios de los Datos

| **Requisito Funcional** | **Nombre**                                          | **Caso de Uso**                             |
|-------------------------|-----------------------------------------------------|---------------------------------------------|
| **RF1**: Configurar los proyectos para la creación de un mapa de activos de datos para uno o varios procesos de negocio | Configuración de Proyectos                       | CDU 1: Elaborar mapa de activos de datos    |
| **RF2**: Seleccionar e incorporar a los implicados de los datos como colaboradores específicos de un proyecto | Selección de Implicados en Proyectos            | CDU 4: Identificar responsables de proyectos de datos |
| **RF5**: Clasificar los datos en categorías tales como confidenciales, no confidenciales, etc. | Clasificación y Categorización de Datos         | CDU 5: Clasificar datos                     |
| **RF6**: Definir dominios de datos como categorías grandes donde englobar varios conjuntos (por ejemplo, RRHH, contabilidad, operaciones, etc.) | Definición de Dominios de Datos                 | CDU 6: Definir dominios de datos            |
| **RF7**: Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato, con un canal de comunicación entre propietarios y consumidores | Gestión de Permisos y Comunicación             | CDU 7: Gestionar y compartir permisos de uso de datos |
| **RF9**: Disponer de un sistema de solicitud, alertas y avisos sobre los conjuntos de datos de los que somos propietarios o a los que solicitamos acceso | Sistema de Alertas y Avisos                    | CDU 9: Sistema de alertas y avisos          |
| **RF10**: Descubrir datos contenidos en las bases de datos de la organización mediante la gestión de las conexiones a repositorios de datos con conectores (JDBC, ODBC, etc.) | Descubrimiento de Datos                         | CDU 10: Descubrir datos en repositorios     |
| **RF12**: Describir el ciclo de vida del dato en los sistemas de información de la organización a través del linaje del dato | Descripción del Ciclo de Vida del Dato         | CDU 12: Describir ciclo de vida del dato (linaje) |
| **RF16**: Realizar evaluaciones de calidad de datos sobre los mapas de activos de datos | Evaluación de Calidad de Datos                  | CDU 16: Realizar evaluaciones de calidad de datos |

#### Implicados en los Datos

| **Requisito Funcional** | **Nombre**                                          | **Caso de Uso**                             |
|-------------------------|-----------------------------------------------------|---------------------------------------------|
| **RF1**: Proponer datos al mapa de datos | Propuesta de Datos al Mapa                       | CDU 1: Elaborar mapa de activos de datos    |
| **RF2**: Proponer metadatos para los datos identificados | Propuesta de Metadatos                           | CDU 8: Crear metadatos de negocio, técnicos y operativos |
| **RF9**: Disponer de un sistema de solicitud, alertas y avisos sobre los conjuntos de datos de los que somos propietarios o a los que solicitamos acceso | Solicitud de Datos y Alertas                    | CDU 9: Sistema de alertas y avisos          |
| **RF16**: Realizar evaluaciones de calidad de datos sobre los mapas de activos de datos | Evaluación de Calidad de Datos                  | CDU 16: Realizar evaluaciones de calidad de datos |

#### Gestores de Seguridad

| **Requisito Funcional** | **Nombre**                                          | **Caso de Uso**                             |
|-------------------------|-----------------------------------------------------|---------------------------------------------|
| **RF7**: Permitir compartir y gestionar los permisos de compartición/autorización del uso del dato, con un canal de comunicación entre propietarios y consumidores | Gestión de Permisos y Comunicación             | CDU 7: Gestionar y compartir permisos de uso de datos |

#### Gestores de Calidad de Datos

| **Requisito Funcional** | **Nombre**                                          | **Caso de Uso**                             |
|-------------------------|-----------------------------------------------------|---------------------------------------------|
| **RF16**: Realizar evaluaciones de calidad de datos sobre los mapas de activos de datos | Evaluación de Calidad de Datos                  | CDU 16: Realizar evaluaciones de calidad de datos |

#### Usuarios de los Metadatos

| **Requisito Funcional** | **Nombre**                                          | **Caso de Uso**                             |
|-------------------------|-----------------------------------------------------|---------------------------------------------|
| **RF8**: Crear nuevos metadatos de negocio, técnicos y operativos para rellenar esos glosarios, catálogos y diccionarios de datos | Creación de Metadatos                           | CDU 8: Crear metadatos de negocio, técnicos y operativos |

## Diagramas de CdU
> ### **Propietario de los Datos**

![Captura de pantalla 2024-11-17 124847](https://github.com/user-attachments/assets/0fe0a8ed-c8be-4666-a89d-3bcce92563ec)

> ### **Implicado en los datos**

![Captura de pantalla 2024-11-17 125257](https://github.com/user-attachments/assets/572ba163-bd86-471b-b555-299aca3b1a65)

> ### **Gestor de Seguridad**

![Captura de pantalla 2024-11-17 125445](https://github.com/user-attachments/assets/3d7fcbc5-7fe6-4a81-8b42-5caca3e55059)

> ### **Gestor de Calidad de los Datos**

![Captura de pantalla 2024-11-17 132726](https://github.com/user-attachments/assets/552d13b6-80e5-49b1-a693-99cb7b2f7d88)

> ### **Usuario de los metadatos**

![Captura de pantalla 2024-11-17 132915](https://github.com/user-attachments/assets/6501dcfd-b037-471a-985c-994bff36422b)


## 3. Priorizar los CdU 
![Captura](https://github.com/user-attachments/assets/ba307cbc-ad4c-4269-badf-4478c287f114)

A continuación, explicaremos brevemente la asignación de prioridades para cada caso de uso, según su relevancia para el funcionamiento del sistema.  

_Prioridad 1_: Son casos de uso esenciales e imprescindibles para el funcionamiento básico y seguro del sistema.  

_Prioridad 2_: Casos de uso más importantes que harán una mejor organización de los datos.  

_Prioridad 3_: Son casos de uso relevantes para mejorar la documentación y estructura. Son útiles, pero no esenciales.  

_Prioridad 4_: Casos de uso secundarios que implementarán detalles para una mejor experiencia del usuario; su impacto en el funcionamiento es mínimo.  

_Prioridad 5_: Son casos de uso opcionales que mejoran la experiencia de usuario con el sistema, como alertas o avisos.  

## 4. Mapear los CDU a iteraciones según los hitos de cada etapa

Por simplicidad seguiremos la siguiente estructura:  

1 CDU : 1 Iteración  

Realizaremos 6 iteraciones (1 por cada integrante del grupo), tal como se especificó en el enunciado de las prácticas de laboratorio.

**It1:** Elaborar mapa de activos de datos  

## 5. Secuencia de las iteraciones junto a los esfuerzos de las disciplinas (RADIT)
![Captura de pantalla 2024-11-23 123254](https://github.com/user-attachments/assets/11d325bc-ff32-45e9-90b9-0484f5376e29)
![Captura de pantalla 2024-11-23 123309](https://github.com/user-attachments/assets/2f6417ba-b059-41e3-98cf-32c2631245f6)





## 6. Planificar las secuencias de las iteraciones, según las restricciones e hipótesis de partida

Contamos con un equipo compuesto por 6 miembros:  

- 1 Coordinador  
- 1 Secretario  
- 2 Expertos en Maven  
- 2 Expertos en Git  

Todos los componentes trabajarán en torno a su jornada laboral de lunes a viernes, en las horas que tengan programadas en la hoja de planificación. La planificación se ha realizado de tal forma que cuadren todas las iteraciones antes del día de entrega del proyecto. Los fines de semana solo se harán reuniones de control para revisar el avance semanal.


## 7. Estimación del esfuerzo, duración y coste del proyecto

![Captura2](https://github.com/user-attachments/assets/5e22f35e-605e-4660-b666-7e0125d1f4ff)

## 8. Simular el Proceso Software de la empresa

Simularemos el proyecto con las siguientes condiciones:  

- La jornada laboral será de 8 horas diarias.  
- El proyecto se entregará el 21-12-2024, siendo esta nuestra fecha de lanzamiento.  
- Se realizarán 6 iteraciones (1 por cada integrante del proyecto).  

Para ver la planificación de nuestro proyecto, véase la hoja "calendario" del fichero Excel de nuestra planificación del laboratorio.  
<br>
- **03/12/2024**:       Este día se han realizado modificaciones para mejora de la página, enfocadas en aspectos visuales y estéticos.