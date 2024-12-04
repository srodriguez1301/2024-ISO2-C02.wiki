Realizado el 28/11/2024.<br><br>
Una vez finalizada la Iteración 2, hoy, 28 de noviembre, damos inicio a la Iteración 3.<br> Aunque llevamos un par de días de retraso respecto a nuestro calendario, nuestro equipo se reunirá para reorganizarnos y asegurarnos de completar la Iteración 3 dentro del plazo establecido.

# 📋 Requisitos de la Iteración #3

![Captura de pantalla 2024-11-29 225356](https://github.com/user-attachments/assets/ed6147f6-e686-478a-b1ef-045ff30cd430)

Realizado por Sandra y Alonso (29/11/2024)
## 🧑‍💻 Cliente
**Requisitos funcionales de cliente:**
 - _RF1:_ Permitir al propietario de datos iniciar sesión y acceder a su área de trabajo.

 - _RF2:_ Habilitar un sistema de comunicación con los consumidores(por ejemplo a través de un chat).

 - _RF3:_ Proporcionar una interfaz para:
    * Crear y configurar proyectos para el mapa de activos.
    * Seleccionar colaboradores y configurar permisos de acceso y seguridad.
    * Identificar, clasificar y categorizar datos dentro de un proyecto.
    * Aprobar o rechazar propuestas y flujos de trabajo.
    * Asignar tareas a colaboradores utilizando un sistema de tickets.
    * Marcar proyectos como finalizados.

**Flujo principal:**

1.  El propietario de datos inicia sesión.

2.  Accede al módulo de proyectos y crea un nuevo proyecto.

3.  Selecciona colaboradores y configura permisos específicos.

4.  Identifica y clasifica los datos relevantes para el proyecto.	

5.  Selecciona los orígenes de datos desde los cuales obtener la información.
	
6.  Comunica los permisos y cambios a los consumidores a través de un canal de comunicación del sistema.

7. Da por finalizado el proyecto una vez cumplidos los objetivos.


**Flujos alternativos:**

1. El propietario intenta iniciar sesión, pero las credenciales son incorrectas. El sistema muestra un mensaje de error.

2. Si una tarea asignada no es aceptada por un colaborador, el sistema notifica al propietario para reasignarla.




## 🖧 Servidor
**Requisitos funcionales de servidor:**
 - _RF1:_ Gestionar las autenticaciones y autorizaciones de los propietarios de datos.

 - _RF2:_ Registrar y almacenar la configuración de los proyectos y los permisos de acceso.

 - _RF3:_ Garantizar la seguridad de los datos compartidos.

 - _RF4:_ Registrar los estados y resultados de los proyectos (activos, en curso, finalizados).

 - _RF5:_ Procesar las solicitudes de incorporación, clasificación, y aprobación/rechazo de datos.

**Flujo principal:**
1. Procesa la autenticación del propietario de datos.

2. Registra la configuración del proyecto y los permisos asignados.

3. Valida y almacena las clasificaciones y categorizaciones de los datos.

4. Procesa los flujos de tareas y actualiza el estado en tiempo real.

5. Proporciona un canal seguro para la comunicación con consumidores.

6. Marca el proyecto como finalizado en el sistema.


**Flujos alternativos:**
1. Si las credenciales de autenticación no son válidas, el servidor bloquea el acceso y registra el intento fallido.

2. Si una tarea no puede procesarse debido a un error en el flujo, el servidor la marca como fallida y envía una notificación.


# 🔍 Análisis

Realizado por: Alonso y Sandra (29/11/2024)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**👤 Cliente**:
 - _Usuario:_ Representa al propietario de datos interactuando con la interfaz de usuario.

 - _Interfaz de Usuario (UI):_ La pantalla del sistema o módulo donde el propietario realiza acciones (crear proyecto, asignar permisos, etc.).

 - _Validador Local:_ Componente que verifica que los datos ingresados por el usuario sean correctos antes de enviarlos al servidor.

 - _Manejador de Solicitudes:_ Empaqueta las solicitudes realizadas por el cliente (crear proyectos, asignar permisos, etc.) y las envía al servidor mediante la API REST.

![Captura de pantalla 2024-11-29 235010](https://github.com/user-attachments/assets/c9b8855a-fb66-48a6-acb9-8421bb812780)




**💾 Servidor**:
 - _Controlador de API:_ Recibe y procesa las solicitudes del cliente (crear proyectos, aprobar permisos, etc.) desde la API REST.

 - _Gestor de Proyectos:_ Se encarga de implementar las reglas de negocio. Gestiona las operaciones relacionadas con proyectos, permisos, flujos de trabajo, asignaciones y estados del sistema.

 - _Repositorio de Datos:_ Base de datos o sistema de almacenamiento donde se guardan los datos del proyecto, permisos, y estados.

 - _Servicio de Gestión de Permisos:_ Verifica los permisos solicitados, actualiza autorizaciones y los valida según las reglas de negocio.

 - _Estado de Clasificación:_ Administra y actualiza el estado de clasificación de los datos en el proyecto.

![Captura de pantalla 2024-11-29 235028](https://github.com/user-attachments/assets/00ff6560-36b9-453b-8ee3-bbf98fa52224)


# 📜 Diseño

Realizado por: Raúl y Steven (30/11/2024)

Hemos realizado la fase de diseño correctamente. El diagrama VPP ha sido subido a la carpeta de diagramas.

Se han creado los siguientes Diagramas de Clases de Dominio con las siguientes clases:

### Cliente - Gestionar y compartir permisos de uso de datos

* **ProjectWorkspace:** Es la clase encargada de la gestión de proyectos.

* **PantallaPrincipal:** Mostrar la interfaz que observara el usuario al iniciar el programa.

* **AutentificacionIU:** El usuario usará esta pantalla para logearse .

* **InterCIServidor:** Recoge todas las funcionalidades del servidor en el diagrama de cliente.

* **Project:** Representa un proyecto.

* **Colaborator:** Representa un colaborador del proyecto.

* **Task:** Representa una tarea.

* **Proposal:** Representa una propuesta.

* **DataSource:** Representa la fuente de datos.

![Cliente](https://github.com/user-attachments/assets/a752a47d-1ada-4bb9-a913-7493e008f0a7)


### Servidor - Gestionar y compartir permisos de uso de datos

* **Clases de dominio:** Todas las clases de dominio mencionadas anteiormente en Cliente.

* **InterfazUsuario:** Es una clase de la capa de presentación encargada de recopilar los datos necesarios para enviar un objeto de tipo Project.

* **InterfazServidor:** Clase de la capa de presentación encargada de recibir el objeto Project previamente generado y realizar las operaciones necesarias, como su validación y almacenamiento, además de responder.


![Servidor](https://github.com/user-attachments/assets/b094d397-f1b0-4542-9706-bbf3f590f303)




# 🛠️ Implementación
- Realizado por: Raúl y Steven (01/12/2024)

Estas ramas forman parte de la Iteración 3 del proyecto y se enfocan en expandir la funcionalidad del sistema con respecto a la gestión de permisos y el uso compartido de datos.

El código está disponible las siguientes ramas:

Esta rama está destinada al desarrollo de las funcionalidades necesarias para gestionar el intercambio de datos y permisos desde el lado del cliente.
- [main_cliente/gestionar-uso-datos](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_cliente/gestionar-uso-datos)

![image](https://github.com/user-attachments/assets/70116946-b31f-4df3-ae1b-a0a2c7c8c74c)

Rama dedicada a la implementación en el servidor, asegurando un control robusto de accesos, manejo de solicitudes de permisos y sincronización con el cliente.

- [main_servidor/gestionar-uso-datos](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_servidor/gestionar-uso-datos)

![image](https://github.com/user-attachments/assets/3bbee0aa-add2-4200-996a-90828920ffe0)


- Realizado por: Raúl y Steven (02/12/2024 - 03/12/2024)

En esta iteración, identificamos un problema relacionado con la creación de la rama, lo que dificultó el desarrollo y el seguimiento del proyecto. Para resolverlo, realizamos los ajustes necesarios, incluyendo una reimplementación de los archivos.

El trabajo ha sido completado y los cambios se han subido al repositorio. Asimismo, se corrigieron y verificaron los enlaces hacia las ramas, ajustando sus nombres para reducir su longitud y evitar posibles conflictos en el futuro.

Con estos cambios, damos por finalizada la etapa de implementación de esta iteración, cumpliendo con el calendario establecido.

# 🌐 Testing

Realizado por: Álvaro y Manuel (04/12/2024)

Hemos realizado el testing de la iteración 2, tanto en el servidor como en el cliente. En cuanto al servidor, los test fueron sin problema, sin embargo con lo que respecta a la parte de cliente, hubo ciertas clases que no pasaron los test y por ende tuvieron que ser parcheadas. Una vez parcheadas pasaron los test sin ningún otro problema adicional.

Dicho testing lo podemos encontrar aquí:

  - [main_cliente/gestionar-uso-datos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/95f8323c6147d9205a9eed9e6d23dae502cebbab)
  - [main_servidor/gestionar-uso-datos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/e65ced1cc8924daa633878f10fcfb7414abdaa7c)

**Cliente:**
![Imagen de WhatsApp 2024-12-04 a las 13 51 14_b3ed6ec0](https://github.com/user-attachments/assets/c959064a-0d01-4d72-9ca5-990434965dcd)   


**Servidor:**  
<img width="341" alt="Captura de pantalla 2024-12-04 a las 9 22 30" src="https://github.com/user-attachments/assets/de6a6c27-b521-4806-9ca5-dfd1e1af9c59">


