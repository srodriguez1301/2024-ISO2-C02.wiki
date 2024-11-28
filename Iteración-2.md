# 📋 Requisitos de la Iteración #2
![Captura de pantalla 2024-11-24 140424](https://github.com/user-attachments/assets/c64ecdf0-6c2a-4234-aed3-357b31beb331)

Realizado por: Alonso y Sandra (22/11/2024)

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

Realizado por: Alonso y Sandra (23/11/2024)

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

Hemos realizado la fase de diseño correctamente. El diagrama VPP se encontrará disponible en las proximas horas.

Se han creado los siguientes Diagramas de Clases de Dominio con las siguientes clases:

### Cliente - Clasificar Datos

* **VistaListaDatos:** Despliega los datos disponibles y permite seleccionar cuáles se quieren clasificar.

* **VistaEstadoClasificacion:** Mostrar el estado de clasificación de cada dato al usuario.

* **VistaClasificacion:** Permitir al usuario asignar categorías a los datos seleccionados.

* **Dato:** Representa un dato que será clasificado, con su estado y categoría.

* **EstadoClasificacion** Enumera el estado de un dato respecto a su clasificación.

* **Categoria** Representa las categorías de clasificación disponibles.

* **InterfazClienteServidor** Recibe respuestas del servidor.

![It2_cliente](https://github.com/user-attachments/assets/8bf684fb-ff65-49b2-8e01-7ed0a5b70c83)

### Servidor - Clasificar Datos

* **InterfazUsuario**: Es una clase de la capa de presentación encargada de recopilar los datos necesarios para enviar un objeto de tipo Dato.

* **InterfazServidor**: Clase de la capa de presentación encargada de recibir el objeto Dato previamente generado y realizar las operaciones necesarias, como su validación y almacenamiento, además de responder.

![It2_servidor](https://github.com/user-attachments/assets/1902e27f-bc30-423f-aae3-07acff9ce338)

# Implementación

Hemos creado las clases conforme a los diagramas realizados, al igual que la iteración anterior se ha generado el codigo a través de Visual Paradigm y se han corregido los errores generados ya que la implementacion automatica de Visual Paradigm no es muy certera.

Ha habido un sobrecoste en la subida de estos archivos a GitHub por lo que nos hemos retrasado algunos dias con respecto a la planificación para realizar la implementación. La parte de testing será realizada lo más rápido posible para empezar con la It3 cuanto antes.

Este problema ha sido provocado por nuestra inexperiencia con la aplicación ya que aún no la dominamos perfectamente y no podiamos tener el repositorio actualizado debido a una serie de errores que no sabiamos porque se producian.

El código esta disponible en las ramas:
- [main_cliente/clasificar-datos](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_cliente/mapear-informacion)
- [main_servidor/clasificar-datos](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_servidor/clasificar-datos)


# Testing
Realizado por: Álvaro y Manuel (28/11/2024)

Hemos realizado el testing de la iteración 2, tanto en el servidor como en el cliente. En cuanto al cliente, los test fueron exitosos en la primera run, sin embargo no sucedió lo mismo con el servidor, del cual tuvimos que cambiar la implementación de forma que los test realizados fuesen exitosos. Una vez modificadas las clases problemáticas y por ende sus test, estos finalmente nos dieron el resutado existoso que esperábamos en un primer momento.

Dicho testing lo podemos encontrar aquí:

  - [main_cliente/clasificar-datos](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_cliente/clasificar-datos)
  - [main_servidor/clasificar-datos](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_servidor/clasificar-datos)

**Cliente:**
![Imagen de WhatsApp 2024-11-28 a las 15 53 10_023662f9](https://github.com/user-attachments/assets/4e9bea18-9b6b-42df-80ab-03bdcbd74868)

**Servidor:**
![Imagen de WhatsApp 2024-11-28 a las 17 50 57_54a452a9](https://github.com/user-attachments/assets/3221ef7e-29b2-43ac-b57f-85af41010203)
