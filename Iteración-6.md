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

- Realizado por: Raúl y Steven (15/12/2024)

## Cliente - Documentar procesos de negocios.

* **UsuarioController:** Coordina la interacción del usuario con la aplicación.
* **ValidadorLocal:** Validar datos antes de enviarlos al servidor.
* **PantallaDocumentacion:** Proporcionar la interfaz gráfica para la documentación.
* **ManejadorSolicitudes:** Gestionar la comunicación entre el cliente y el servidor.
* **Usuario:** Representar al usuario del sistema.
* **Docuemento:** Representar un proceso documentado.
* **ProcesoNegocio:** Modelar los procesos específicos que se documentan.
* **HistorialVersiones:** Registrar los cambios en la documentación.

![Cliente](https://github.com/user-attachments/assets/9ef484e9-9faf-483a-a545-c678c0c18929)

## Servidor - Documentar procesos de negocios.

* **InterfazCrearUsuario:** Esta clase se encarga de enviar los datos al servidor.
* **InterfazCrearServidor:** Esta clase se encargará de interactuar con el servidor para cumplir con los requisitos funcionales especificados, gestionando las operaciones de almacenamiento, validación, control de versiones, búsqueda y generación de reportes.

![Servidor](https://github.com/user-attachments/assets/fb8b7126-b83c-4cdd-ae6d-58d69bf2fdd4)


# 🛠️ Implementación

- Realizado por: Raúl y Steven (15/12/2024)

Estas ramas forman parte de la Iteración 6 del proyecto y se enfocan en expandir la funcionalidad del sistema con respecto a la gestión de permisos y el uso compartido de datos.

El código está disponible las siguientes ramas:

Esta rama está destinada al desarrollo de las funcionalidades necesarias para gestionar el intercambio de datos y permisos desde el lado del cliente.

- [main_cliente/crear-metadatos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/41e511645dd346e4cf58be32aeab676313fd6a8b)

![image](https://github.com/user-attachments/assets/0787bd02-7672-4051-ac67-4f73bba9e1dd)

Rama dedicada a la implementación en el servidor, asegurando un control robusto de accesos, manejo de solicitudes de permisos y sincronización con el cliente.

- [main_servidor/crear-metadatos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/79884408951719988292d7e4e1ff63816cdc3b0d)

![image](https://github.com/user-attachments/assets/9528c6a8-964d-4d01-980d-8a077b01beec)



# 🌐 Testing

Realizado por: Álvaro y Manuel (16/12/2024)

Hemos realizado el ultimo testing, hemos tenido problemas al probar el servidor ya que habia operaciones de almacenamiento y otros tests daban error también pero hemos solucionado todo. En cuanto al cliente, los test han ido a la perfección y no ha hecho falta ninguna corrección.

El testing se encuentra aquí:

  - [main_cliente/documentar-procesos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/764c2813327215ab20cfdb11781659e03c6c0119)
  - [main_servidor/documentar-procesos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/d9d8c8f3aea15c7c0aa5797ba38d8a518668d022)

**Cliente:**
![image](https://github.com/user-attachments/assets/a5b0e3d9-353f-4806-9aa9-eff8d99a3b0d)


**Servidor:**  
<img width="342" alt="Captura de pantalla 2024-12-16 a las 17 35 35" src="https://github.com/user-attachments/assets/2cad7781-26a9-4e24-90aa-e3dfe860cc48" />
