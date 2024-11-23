
# 📋 Requisitos de la Iteración #1

Realizado por: Alonso y Sandra (18/11/2024)

![image](https://github.com/user-attachments/assets/171f05d9-6323-40a8-9cbc-c18723f71c5c)
## 🧑‍💻 Cliente
**Requisitos funcionales de cliente:**
 - _RF1:_ El cliente podrá visualizar un formulario para ingresar información de los activos de datos.

 - _RF2:_ El cliente podrá enviar el formulario al servidor para su procesamiento.

 - _RF3:_ El cliente podrá visualizar un resumen del mapa de activos generado.

 - _RF4:_ Permitir al usuario editar o eliminar activos previamente ingresados.


**Flujo principal:**
1. El usuario accede al módulo "Mapa de activos de datos" desde la interfaz del cliente.

2. El cliente presenta un formulario con los campos necesarios: nombre del activo, tipo, descripción, ubicación, relaciones con otros activos, etc.

1. El usuario ingresa la información de los activos y selecciona "Enviar".

1. El cliente valida localmente los datos (campos requeridos y formatos).

1. Los datos se envían al servidor.

1. El cliente espera la respuesta del servidor.

**Flujos alternativos:**
1. Si el usuario omite campos obligatorios, el cliente muestra un mensaje de error y no permite enviar el formulario

1. Si el servidor devuelve un error de procesamiento (e.g., datos duplicados), el cliente informa al usuario y permite corregir los datos ingresados.




## 🖧 Servidor
**Requisitos funcionales de servidor:**
 - _RF1:_ Recibir y procesar los datos enviados desde el cliente.

 - _RF2:_ Validar los datos recibidos (integridad, formato, duplicados).

 - _RF3:_ Almacenar los activos en una base de datos centralizada.

 - _RF4:_ Generar un mapa visual con las relaciones de los activos ingresados.

 - _RF5:_ Enviar el resumen del mapa generado al cliente.

**Flujo principal:**
1. El servidor recibe la solicitud del cliente con los datos de los activos de datos.

2. Valida los datos recibidos.

1. Almacena los activos en la base de datos.

1. Genera el mapa de activos en formato visual, considerando las relaciones y dependencias entre los activos.

1. Devuelve al cliente un resumen del mapa, incluyendo el identificador único del mapa y su representación gráfica.

**Flujos alternativos:**
1. Si los datos están incompletos o tienen errores de formato, el servidor devuelve un mensaje de error con detalles.

1. Si el tamaño de los datos excede los límites permitidos, el servidor rechaza la solicitud e informa al cliente.




# 🔍 Análisis

Realizado por: Sandra y Alonso (19/11/2024)

Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:

**👤 Cliente**:
 - _Usuario:_ Representa la persona que interactúa con el sistema. Envía una solicitud inicial a la Interfaz de Usuario (UI).

 - _Interfaz de Usuario (UI):_ Es el módulo donde el usuario interactúa, por ejemplo, a través de formularios. Envía los datos al Validador Local.

 - _Validador Local:_ Valida los datos ingresados por el usuario. Si los datos son válidos, los pasa al Manejador de Solicitudes.

 - _Manejador de Solicitudes:_ Toma los datos validados y los empaqueta en una solicitud API para ser enviada al servidor.
 

![Captura de pantalla 2024-11-19 090158](https://github.com/user-attachments/assets/87432171-e006-49aa-8d7e-0cda9fc0623b)


**💾 Servidor**:
 - _Controlador de API:_ Recibe las solicitudes entrantes desde el cliente. Desempaqueta los datos y los pasa al Servicio Principal.

 - _Servicio Principal:_ Maneja la lógica de negocio principal. Interactúa con el Repositorio de Datos.

 - _Repositorio de Datos:_ Encargado de realizar operaciones con la base de datos, como almacenar, recuperar o actualizar datos.


![Captura de pantalla 2024-11-19 091732](https://github.com/user-attachments/assets/b7e4bed1-5810-475f-83b2-49dc27ce0b0d)


# 📜 Diseño

Realizado por: Raúl y Steven (19/11/2024)

El 3 de noviembre se realizó la planificación sobre este apartado. Debido a problemas con el entorno de Visual Paradigm, este apartado se terminó de realizar el 19 de noviembre.
<br><br>Se han creado los siguientes Diagramas de Clases de Dominio con las siguientes clases:

## Cliente - Elaboración de Mapas
* **formularioCliente:** Muestra el formulario al usuario, permite validar, enviar, editar o eliminar activos de datos desde el cliente al servidor.

* **InterfazClienteServidor:** Recibe respuestas del servidor, como el mapa generado o un resumen de activos.

* **crearActivoDeDatos:** Representa los datos de un activo individual, incluyendo su identificación, nombre, descripción y estado.

* **mapaActivo:** Representa el mapa generado con los activos y sus relaciones, que es enviado al cliente por el servidor.<br>

![image](https://github.com/user-attachments/assets/3e7c019d-9591-4f37-a3db-62913194701a)


## Servidor- Elaboración de Mapas de Activos de Datos
* **InterfazEventoUsuario:** Es una clase de la capa de presentación encargada de recopilar los datos necesarios para generar un objeto de tipo _crearActivoDeDatos_ y llevar a cabo su creación.

* **InterfazEventoServidor:** Clase de la capa de presentación encargada de recibir el objeto _crearActivoDeDatos_ previamente generado y realizar las operaciones necesarias, como su validación y almacenamiento, además de generar el mapa visual.

* **crearActivoDeDatos:** Clase de la capa de dominio que encapsula los datos necesarios para representar un activo. Incluye constructores, métodos getter y setter para gestionar los datos.

* **estadoActivo:** Clase de la capa dominio de tipo enumeración utilizada para representar los diferentes estados en los que puede estar un activo. (_CREADO, VALIDADO, GENERADO_)

* **mapaActivo:** Clase de la capa de dominio encargada de representar el mapa generado con los activos y sus relaciones. Incluye atributos y métodos para gestionarlas.

![image](https://github.com/user-attachments/assets/5dff1ddf-9fb6-4aec-920c-a3dc7aabf463)


# Implementación
Realizado por: Raul y Steven (23/11/2024)
A partir de los diagramas realizados en la iteración anterior mediante la herramienta VisualParadigm se generarán las clases automaticamente con una estructura de codigo. 

Nuestro código respecto a el servidor esta disponible en:
- [main_servidor/mapear_información](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_servidor/mapear_informacion)

Nuestro código respecto a el cliente esta disponible en:
- [main_cliente/mapear-información](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_cliente/mapear-informacion)

*Estamos teniendo algunos problemas con el código, por tanto, aún nos falta realizar el código.*

Al final, hemos resuelto los problemas con el codigo y con maven. Todo se ha trazado en el control de versiones donde se encuentran los dos commits de servidor y cliente.

Tenemos un leve retraso en la It1 y por ende empezaremos la It2 mas tarde.

# Testing
Realizado por: Álvaro y Manuel(23/11/2024)

Hemos ya resuelto todos los problemas sobre maven y la gestion de proyectos en Eclipse. Tenemos un retraso en el Testing y Implementación por lo cual los dos tienen la misma fecha y estan fuera de la planificación inicial.  

Hoy dia 23/11 ya tenemos una idea general de como se estructuran los proyectos maven y como vamos a usar la ramas.

En testing tambien hemos realizado servidor y cliente, esta disponible aqui:
- [main_servidor/mapear_información](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_servidor/mapear_informacion)
- [main_cliente/mapear-información](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_cliente/mapear-informacion)

Hemos corrido los test en Junit y estos han sido los resultado finales de cada clase: 
> **Cliente:**
<img width="339" alt="Captura de pantalla 2024-11-23 a las 19 19 13" src="https://github.com/user-attachments/assets/5af05deb-d5c9-4187-9dd0-05f16dfa9383">   
 
> **Servidor:** 
<img width="343" alt="Captura de pantalla 2024-11-23 a las 19 48 12" src="https://github.com/user-attachments/assets/0609e671-bc31-4fc4-b5f8-cc336c33fc15">   

- Por último, también hemos añadido los 2 commits a la sección de control de versiones en el apartado en la wiki de trazabilidad.
