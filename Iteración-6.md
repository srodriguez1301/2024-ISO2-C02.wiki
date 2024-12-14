_**Realizado: 14/12/2024**_

Hemos terminado la IT5 mucho antes de lo planificado y, además, estamos bajo costes.

Ahora daremos comienzo con la IT6, aprovechando el buen ritmo que llevamos.

# 📋 Requisitos de la Iteración #6
![image](https://github.com/user-attachments/assets/846fd2da-4c57-409c-b3be-b7dd0c2c38f9)

Realizado por Sandra y Alonso (14/12/2024)
## 🧑‍💻 Cliente
**Requisitos funcionales de cliente:**
 - _RF1:_ Permitir a los usuarios crear y editar documentación de procesos de negocio.

 - _RF2:_ Proporcionar plantillas predefinidas para estructurar la documentación.

 - _RF3:_ Permitir adjuntar archivos relacionados (diagramas, imágenes, documentos, etc.). 

 - _RF4:_ Facilitar la búsqueda y visualización de procesos previamente documentados.

 - _RF5:_ Implementar un sistema de control de versiones para rastrear cambios en la documentación.

**Flujo principal:**

1. El usuario accede al módulo “Documentar Procesos de Negocio”.

2. Selecciona una plantilla o inicia la documentación desde cero.

3. Completa los campos de la plantilla: descripción del proceso, actores, entradas, salidas, actividades, puntos de decisión, etc.

4. Guarda la documentación en el sistema.

5. Puede adjuntar archivos relacionados.

6. El cliente envía los datos al servidor para su almacenamiento.




**Flujos alternativos:**

1. Si el usuario omite campos obligatorios, el cliente muestra un mensaje de error y evita el guardado.

2. Si ocurre un error al adjuntar archivos (formato o tamaño no permitido), el cliente notifica al usuario para corregir.




## 🖧 Servidor
**Requisitos funcionales de servidor:**
 - _RF1:_ Almacenar y gestionar la documentación de procesos de negocio en la base de datos.

 - _RF2:_ Validar que los documentos cargados cumplan con las reglas de negocio.

 - _RF3:_ Mantener un sistema de control de versiones que registre cambios realizados en la documentación.

 - _RF4:_ Proporcionar mecanismos para buscar y recuperar documentación específica.

 - _RF5:_ Facilitar la generación de reportes que incluyan detalles de los procesos documentados.





**Flujo principal:**
1. El servidor recibe la solicitud del cliente con los datos del proceso documentado.

2. Valida los datos ingresados (e.g., campos obligatorios y formatos de archivos adjuntos).

3. Almacena la documentación en la base de datos y crea un registro de versión inicial.

4. Proporciona al cliente un identificador único para el proceso documentado.

5. Permite realizar consultas de procesos y sus versiones mediante una API.


**Flujos alternativos:**
1. Si los datos enviados están incompletos o contienen errores, el servidor rechaza la solicitud y envía un mensaje de error detallado.

2. Si un archivo excede el tamaño permitido, el servidor lo rechaza e informa al cliente.


# 🔍 Análisis
Realizado por: Alonso y Sandra (14/12/2024)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**👤 Cliente**:
 - _Usuario:_ Representa al usuario que documenta procesos o consulta información existente.

 - _Interfaz de Usuario (UI):_ Pantalla o módulo para crear, visualizar y editar la documentación.

 - _Validador Local:_ Comprueba que los datos ingresados sean válidos antes de enviarlos al servidor.

 - _Manejador de Solicitudes:_ Envía las solicitudes de creación, edición o consulta al servidor.

![image](https://github.com/user-attachments/assets/45de5843-ca05-4dcf-bea5-989e1dd0a9f3)



**💾 Servidor**:
 - _Controlador de API:_ Gestiona las solicitudes del cliente relacionadas con la documentación de procesos.

 - _Servicio de Documentación:_ Implementa las reglas de negocio para almacenar, versionar y recuperar documentación.

 - _Repositorio de Documentación:_ Almacena los datos relacionados con los procesos documentados y sus archivos adjuntos.

![image](https://github.com/user-attachments/assets/f4c530f7-2603-4025-903a-d411b92ea0c3)


# 📜 Diseño

# 🛠️ Implementación

# 🌐 Testing