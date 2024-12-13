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

Realizado por: Raúl y Steven (08/12/2024)

## Cliente - Definir dominio de datos

* **Usuario:** Representa al usuario del programa.
* **InterfazUsuario:** Representa las pestañas que manejara el usuario.
* **ValidadorLocal:** Es la clase encargada de validar los datos.
* **ManejadorSolicitudes:** Es la clase encargada de enviar el dominio y obtener la lista de ellos.
* **Dominio:** La clase Dominio representa un grupo o categoría en la que se pueden organizar y gestionar los activos de datos. Su función principal es encapsular información y funcionalidades relacionadas con los dominios en el sistema.
* **Activo:** La clase Activo representa un elemento específico (como un archivo, un dataset o un recurso) que se puede asignar a un dominio. Esencialmente, es un recurso que pertenece a uno o varios dominios.


![Cliente](https://github.com/user-attachments/assets/fb264ed6-c5e3-430e-bafd-25a73c62a7f6)

## Servidor - Definir dominio de datos

A parte de las clases de dominio tenemos:

* **InterfazCrearUsuario:** Es la clase encargada de enviar el Dominio.
* **InterfazCrearServidor:** Permite registrar, actualizar y eliminar dominios de datos en la base de datos.  Validar que los dominios de datos cumplan con las reglas de negocio. Asignar activos de dominios y proporcionar información estructurada de los dominios y sus activos al cliente.

![Servidor](https://github.com/user-attachments/assets/5344f5b8-77ac-45b0-b442-56b4119ba5db)




# 🛠️ Implementación

- Realizado por: Raúl y Steven (09/12/2024)

Estas ramas forman parte de la Iteración 4 del proyecto y se enfocan en expandir la funcionalidad del sistema con respecto a la gestión de permisos y el uso compartido de datos.

El código está disponible las siguientes ramas:

Esta rama está destinada al desarrollo de las funcionalidades necesarias para gestionar el intercambio de datos y permisos desde el lado del cliente.

- [main_cliente/gestionar-uso-datos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/b9a792de67f6f808a22948eda6f510bfd00a6af7)

![image](https://github.com/user-attachments/assets/bff04028-0d51-4df0-8226-824a22e2916b)

Rama dedicada a la implementación en el servidor, asegurando un control robusto de accesos, manejo de solicitudes de permisos y sincronización con el cliente.

- [main_servidor/gestionar-uso-datos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/58981a1b87d66e8e0a0a9238abd2c8e23e7777c9)

![image](https://github.com/user-attachments/assets/b8e2b187-c0ce-4aa8-bd53-20887bbb7133)




# 🌐 Testing

Realizado por: Álvaro y Manuel (10/12/2024)

Hemos realizado el testing de la iteración 4, todos los test han pasado correctamente tanto de el servidor como de el cliente

El testing se encuentra aquí:

  - [main_cliente/definir-dominios-datos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/917cf4b5b7b97bad251368bc76f5332a7ef7080e)
  - [main_servidor/definir-dominios-datos](https://github.com/srodriguez1301/2024-ISO2-C02/commit/b0843ffdfd03b13e9d73d13a478d6013a3ce4a47)

**Cliente:**
![image](https://github.com/user-attachments/assets/82477a78-7c21-49c2-97f5-c8d3f917a6cb)

**Servidor:**  
<img width="341" alt="tests" src="https://github.com/user-attachments/assets/d5c61099-c50e-46ad-bc83-6aa8ca2c36a5">



