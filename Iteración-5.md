_**Realizado: 11/12/2024**_

Como en las iteraciones anteriores, vamos a reunirnos para organizarnos y aclarar cualquier duda que tengamos. 

Seguimos cumpliendo con el calendario, así que en los próximos días iremos subiendo los avances.

# 📋 Requisitos de la Iteración #5
![Captura de pantalla 2024-12-11 163555](https://github.com/user-attachments/assets/17594363-fbc1-4ed2-b52e-3b48ce0a447c)

Realizado por Sandra y Alonso (11/12/2024)
## 🧑‍💻 Cliente
**Requisitos funcionales de cliente:**
 - _RF1:_ Permitir al usuario introducir nuevos metadatos desde la interfaz de usuario.

 - _RF2:_ Validar que los metadatos introducidos cumplan con el formato requerido antes de ser enviados al servidor.

 - _RF3:_ Notificar al usuario en caso de errores de validación o problemas al enviar los datos. 

 - _RF4:_ Mostrar una vista previa de cómo se verán los metadatos antes de enviarlos.

**Flujo principal:**

1. El usuario selecciona la opción de "Crear Metadatos" en la interfaz.

2. La interfaz solicita la información necesaria, como nombre, descripción, tipo de metadato (negocio, técnico, operativo), y otros detalles específicos.

3. El sistema valida localmente los datos introducidos para verificar formato, campos requeridos, y consistencia.

4. Los datos validados son empaquetados y enviados al servidor mediante una solicitud API. 



**Flujos alternativos:**

1. Al intentar enviar los datos, no se puede establecer una conexión con el servidor.

2. El sistema detecta que los datos introducidos no cumplen con los requisitos (ejemplo: campo vacío).



## 🖧 Servidor
**Requisitos funcionales de servidor:**
 - _RF1:_ Verificar que los metadatos enviados desde el cliente sean válidos y cumplan con las políticas organizacionales.

 - _RF2:_ Guardar los nuevos metadatos en los glosarios, catálogos y diccionarios de datos correspondientes.

 - _RF3:_ Registrar los cambios en un historial para auditoría.

 - _RF4:_ Informar al cliente sobre el éxito o error del proceso de creación.

 - _RF5:_ Clasificar automáticamente los metadatos en función de sus atributos.





**Flujo principal:**
1. El Controlador de API recibe la solicitud del cliente y la pasa al Servicio de Gestión de Metadatos.

2. El Servicio de Gestión de Metadatos valida nuevamente la información.

3. Si la validación es exitosa:
      * Los metadatos se guardan en el Repositorio de Datos.
      * Se actualizan los glosarios, catálogos o diccionarios de datos.
      * Se registra la operación en el historial de cambios.
      * Se genera una notificación de éxito para el cliente.

4. El Controlador de API envía la respuesta al cliente.


**Flujos alternativos:**
1. La solicitud llega al servidor, pero los datos no cumplen con las políticas organizacionales (ejemplo: campos duplicados).

2. Se produce un problema al intentar guardar los datos en el repositorio.

3. El servidor no puede categorizar los metadatos automáticamente debido a ambigüedades.

# 🔍 Análisis
Realizado por: Alonso y Sandra (11/12/2024)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**👤 Cliente**:
 - _Usuario:_ Representa al usuario que interactúa con la interfaz para crear los metadatos.

 - _Interfaz de Usuario (UI):_ Pantalla o módulo que permite al usuario introducir los metadatos necesarios.

 - _Validador Local:_ Componente que verifica que los datos introducidos cumplen con los requisitos antes de enviarlos al servidor.

 - _Manejador de Solicitudes:_ Componente que empaqueta los datos validados y los envía al servidor mediante una solicitud API REST.

![image](https://github.com/user-attachments/assets/eb52411d-4de5-4e23-aedc-d9595cf05869)



**💾 Servidor**:
 - _Controlador de API:_ Recibe las solicitudes del cliente y las redirige al servicio correspondiente.

 - _Servicio de Gestión de Metadatos:_ Lógica de negocio encargada de validar los datos, clasificarlos, y realizar las operaciones principales.

 - _Estado de Clasificación:_ Representa el estado actual de la clasificación o categorización de los metadatos.
 
 - _Historial de Cambios:_ Componente que almacena un registro de auditoría de los cambios realizados en los metadatos.

 - _Repositorio de Datos:_ Base de datos o sistema de almacenamiento donde se guardan los metadatos y sus relaciones.

![image](https://github.com/user-attachments/assets/2a7ebe12-f579-469b-9ce3-49437fd36c5d)


# 📜 Diseño

- Realizado por: Raúl y Steven (12/12/2024)

## Cliente - Crear Metadatos de negocio, técnicos y operativos

* **Interfaz:** Clase encargada de solicitar los metadatos, mostrar los errores de validación y la vista previa.
* **ValidadorLocal:** Verifica la consistencia y valida los campos obligatorios
* **ManejadorDeSolicitudes:** Envia las solicitudes y maneja los errores del servidor.
* **Respuesta Servidor:** Modela la información devuelta por el servidor tras procesar una solicitud. Actúa como una representación local de la respuesta para que el sistema pueda interpretarla y tomar decisiones basadas en ella.
* **Usuario:** Representa a la persona o entidad que interactúa con el sistema para crear, modificar, y gestionar metadatos.**
* **Metadato:** Representa la información estructurada que el usuario crea y gestiona. Es la entidad principal que se manipula en el sistema**

![Cliente](https://github.com/user-attachments/assets/9548b4ca-af24-4d65-b8a9-e7261adead64)



## Servidor - Crear Metadatos de negocio, técnicos y operativos

* **InterfazCrearUsuario:** Envia el usuario y los metadatos.
* **InterfazCrearServidor:** Esta clase se encarga de verificar los metadatos, guardar los metadatos, registrar cambios, informar al cliente y clasificar metadatos.

![Servidor](https://github.com/user-attachments/assets/beec2776-7958-438b-84fc-fee7e06231a6)


# 🛠️ Implementación



- Realizado por: Raúl y Steven (13/12/2024)

Estas ramas forman parte de la Iteración 5 del proyecto y se enfocan en expandir la funcionalidad del sistema con respecto a la gestión de permisos y el uso compartido de datos.

El código está disponible las siguientes ramas:

Esta rama está destinada al desarrollo de las funcionalidades necesarias para gestionar el intercambio de datos y permisos desde el lado del cliente.

- [main_cliente/crear-metadatos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/397d046b351e0760f4a2ac017ce6e5751df908ae)

![image](https://github.com/user-attachments/assets/f6db0693-eeef-4f58-91d9-23fc59958a0c)

Rama dedicada a la implementación en el servidor, asegurando un control robusto de accesos, manejo de solicitudes de permisos y sincronización con el cliente.

- [main_servidor/crear-metadatos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/2fa5de12f234b62ed4ff7d188b31f4971f252c4a)

![image](https://github.com/user-attachments/assets/34228296-af60-4736-8a3c-7726d7f4d6b7)

# 🌐 Testing

Realizado por: Álvaro y Manuel (13/12/2024)

Hemos realizado el testing de la iteración 5, todos los test han pasado correctamente tanto de el servidor como de el cliente. Con respecto al cliente hemos de de decir que para que corriesen los test, hemos tenido que corregir un muy pequeño error de sintaxis que había por la generación de código del visual.

El testing se encuentra aquí:

  - [main_cliente/crear-metadatos](https://github.com/srodriguez1301/2024-ISO2-C02/pull/45/commits/116ff1c2d4f432f8edd7666296ddbbe5a2e07199)
  - [main_servidor/crear-metadatos]()

**Cliente:**
![Imagen de WhatsApp 2024-12-13 a las 17 56 47_4b62a74e](https://github.com/user-attachments/assets/ce83ada2-d2f2-4b90-a286-0b84a4eba92d)

**Servidor:**  
<img width="346" alt="Captura de pantalla 2024-12-13 a las 19 52 26" src="https://github.com/user-attachments/assets/dff02f94-378f-429e-acda-7dd71235ed8f" />

