**05/12/2024**

Una vez finalizada la Iteración 3, hemos cumplido con el calendario establecido. Hoy daremos inicio a la Iteración 4. 
Nos reuniremos para organizarnos y aclarar cualquier duda o problema que pueda surgir. En los próximos días iremos subiendo los avances correspondientes.

# 📋 Requisitos de la Iteración #4

![image](https://github.com/user-attachments/assets/69610359-4fb2-44fa-9740-f74473bd2c28)

Realizado por Sandra y Alonso (05/12/2024)
## 🧑‍💻 Cliente
**Requisitos funcionales de cliente:**
 - _RF1:_ Permitir a los usuarios visualizar la lista de dominios de datos existentes.

 - _RF2:_ Proporcionar una interfaz para crear nuevos dominios de datos.

 - _RF3:_ Permitir la edición o eliminación de dominios de datos ya existentes.

 - _RF4:_ Asignar activos de datos a un dominio específico desde la interfaz del usuario.

**Flujo principal:**

1.  El usuario accede al módulo de "Gestión de Dominios de Datos".

2.  El cliente muestra la lista de dominios ya existentes, si los hay.

3.  El usuario selecciona "Crear Dominio", introduce un nombre, una descripción y configura atributos del dominio.

4.  El usuario guarda el dominio creado.	

5.  El cliente valida los datos ingresados localmente y los envía al servidor.


**Flujos alternativos:**

1. Si el nombre del dominio ya existe, el cliente muestra un mensaje de error y solicita un nuevo nombre.

2. Si algún campo requerido está vacío, el cliente evita el envío y notifica al usuario.



## 🖧 Servidor
**Requisitos funcionales de servidor:**
 - _RF1:_ Registrar, actualizar y eliminar dominios de datos en la base de datos.

 - _RF2:_ Validar que los dominios de datos cumplan con las reglas de negocio (e.g., nombres únicos).

 - _RF3:_ Permitir asignar activos de dominios, verificando que no haya.

 - _RF4:_ Proporcionar información estructurada de los dominios y sus activos al cliente.


**Flujo principal:**
1. Recibe la solicitud del cliente para crear o gestionar un dominio de datos.

2. Valida los datos ingresados, como la unicidad del nombre del dominio.

3. Guarda o actualiza la información en la base de datos.

4. Devuelve al cliente una confirmación o notificación del éxito del proceso.



**Flujos alternativos:**
1. Si el dominio ya existe, el servidor rechaza la solicitud y notifica al cliente.

2. Si los activos asignados no cumplen con las reglas de negocio, el servidor retorna un mensaje de error con detalles.


# 🔍 Análisis

Realizado por: Alonso y Sandra (05/12/2024)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**👤 Cliente**:
 - _Usuario:_ Representa al usuario que interactúa con el sistema para gestionar dominios de datos.

 - _Interfaz de Usuario (UI):_ Presenta formularios y vistas para gestionar dominios.

 - _Validador Local:_ Comprueba que los datos ingresados cumplan con requisitos básicos antes de enviarlos al servidor.

 - _Manejador de Solicitudes:_ Transfiere las acciones del usuario al servidor mediante API REST.

![image](https://github.com/user-attachments/assets/8203864e-82e0-441d-9c23-0249d15aa549)





**💾 Servidor**:
 - _Controlador de API:_ Gestionar solicitudes del cliente relacionadas con la creación, edición y asignación de dominios.

 - _Servicio de Dominios:_ Implementa las reglas de negocio para validar, crear y gestionar dominios de datos.

 - _Repositorio de Datos:_ Almacena información sobre dominios y las relaciones con activos.


![image](https://github.com/user-attachments/assets/0ee6b809-90c0-428e-bad0-7b554e2c19bc)



# 📜 Diseño

# 🛠️ Implementación

# 🌐 Testing