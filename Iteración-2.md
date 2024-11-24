# 📋 Requisitos de la Iteración #2
![Captura de pantalla 2024-11-24 140424](https://github.com/user-attachments/assets/c64ecdf0-6c2a-4234-aed3-357b31beb331)


## 🧑‍💻 Cliente
**Requisitos funcionales de cliente:**
 - _RF1:_ Mostrar al usuario una lista de datos disponibles para la clasificación.

 - _RF2:_ Permitir al usuario seleccionar uno o varios datos para clasificarlos.

 - _RF3:_ Ofrecer una interfaz que permita elegir la categoría de clasificación para cada dato.

 - _RF4:_ Validar que los datos seleccionados reciban una categoría válida antes de enviarlos al servidor.

 - _RF5:_ Permitir al usuario visualizar el estado de la clasificación de un dato (ya clasificado o pendiente).


**Flujo principal:**
1.	El usuario accede al módulo de clasificación de datos.

2.	Se despliega una lista de datos con sus atributos relevantes (e.g,, nombre, ubicación).

3.	El usuario selecciona uno o más datos para clasificarlos.

4.	El usuario elige una categoría para cada dato de la lista.

5.	Los datos clasificados se envían al servidor para su almacenamiento.

6.	El cliente actualiza la interfaz para mostrar el nuevo estado de clasificación.


**Flujos alternativos:**
1.	Si el usuario no selecciona datos o no asigna una categoría, el cliente muestra un mensaje de error.

2.	Si el servidor devuelve un error (e.g., categoría inválida o problemas de conectividad), el cliente notifica al usuario y conserva el estado previo de los datos.




## 🖧 Servidor
**Requisitos funcionales de servidor:**
 - _RF1:_ Recibir los datos clasificados enviados por el cliente.

 - _RF2:_ Validar las categorías asignadas (formato, existencia en la lista predefinida de categorías).

 - _RF3:_ Almacenar la información de clasificación en la base de datos.

 - _RF4:_ Gestionar solicitudes de recuperación de datos según su categoría.

 - _RF5:_ Responder al cliente con el estado de la operación (éxito o error).

**Flujo principal:**
1.	El servidor recibe la solicitud del cliente con los datos clasificados.

2.	Valida las categorías asignadas a los datos.

3.	Si son válidas, actualiza la base de datos con la información de clasificación.

4.	Responde al cliente con el estado de la operación.


**Flujos alternativos:**
1.	Si una categoría no es válida o falta información, el servidor devuelve un error detallado.

2.	Si ocurre un fallo al intentar actualizar la base de datos, el servidor informa del error al cliente y registra el incidente.




# 🔍 Análisis

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**👤 Cliente**:
 - _Usuario:_ Representa al usuario que clasifica los datos en el sistema. Envía una solicitud inicial a la Interfaz de Clasificación.

 - _Interfaz de Clasificación:_ Muestra la lista de datos al usuario y permite asignar categorías. Envía los datos al Validador Local

 - _Validador Local:_ Verifica que los datos seleccionados tienen categorías asignadas y estas son válidas antes de enviarlos. Si los datos son válidos, los pasa al Manejador de Solicitudes. 

 - _Manejador de Solicitudes:_ Envía los datos clasificados al servidor mediante una API.


![image](https://github.com/user-attachments/assets/9456b97c-c573-4940-96f5-a7a4b9d69778)

**💾 Servidor**:
 - _Controlador de API:_ Recibe las solicitudes de clasificación de datos el cliente y las pasa al servicio correspondiente.

 - _Servicio de Clasificación:_ Contiene la lógica de negocio para validar las categorías y actualizar la base de datos.

 - _Repositorio de Datos:_ Se encarga de gestionar las operaciones con la base de datos (actualizaciones, consultas, etc.).

 - _Categoría:_ Representa las categorías disponibles para clasificar datos (e.g., confidencial, no confidencial).

 - _Estado de Clasificación:_ Enumera el estado actual de un dato con respecto a su clasificación (e.g., pendiente, clasificación).

![image](https://github.com/user-attachments/assets/007c97e9-2752-4e28-9e76-3e16881c05e9)

# 📜 Diseño

Realizado por: Raúl y Steven (24/11/2024)
