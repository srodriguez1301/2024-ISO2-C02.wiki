
# 📋 Requisitos de la Iteración #1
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




Se han implementado las 3 capas de Presentacion, Dominio y Persistencia.

## Presentación

**1. ControladorActivoDeDatos** 

Responsabilidad: Este controlador actúa como intermediario entre la capa de presentación y la capa de dominio para gestionar los activos de datos.

Métodos:
- crearActivoDeDatos(nombre: String, descripcion: String): Permite crear un nuevo activo de datos proporcionando un nombre y una descripción.
- listarActivosDeDatos() : List<ActivoDeDatos>: Devuelve una lista de todos los activos de datos existentes.

**2. VistaActivoDeDatos**

Responsabilidad: Representa la interfaz de usuario o la vista que interactúa con el controlador. Se encarga de mostrar los activos de datos y recibir información del usuario.

Métodos:
- mostrarActivos(activos: List<ActivoDeDatos>): Muestra en la interfaz los activos de datos.
- recibirDatosDelUsuario() : ActivoDeDatos: Recibe los datos introducidos por el usuario y los convierte en un objeto ActivoDeDatos.

## Dominio

**3. ActivoDeDatos**

Responsabilidad: Esta clase representa el modelo de un activo de datos y contiene la información relevante sobre dicho activo.

Atributos:
- id: String: Identificador único del activo de datos.
- nombre: String: Nombre del activo de datos.
- descripcion: String: Descripción del activo de datos.
- clasificacion: Clasificacion: Clasificación del activo de datos (por ejemplo, confidencialidad).
- fecha: String: Fecha asociada al activo.
- atributos: List<Atributo>: Lista de atributos que detallan propiedades adicionales del activo.

Métodos:
- añadirAtributo(atributo: Atributo) : void: Permite agregar un nuevo atributo al activo.
- eliminarAtributo(atributo: Atributo) : void: Permite eliminar un atributo específico del activo.
- actualizarDescripcion(descripcion: String) : void: Permite actualizar la descripción del activo.

**4. Atributo**

Responsabilidad: Representa un atributo individual de un activo de datos, proporcionando detalles específicos sobre el mismo.

Atributos:
- nombre: String: Nombre del atributo.
- valor: String: Valor del atributo.

Métodos:
- obtenerValor() : String: Permite obtener el valor del atributo.
- actualizarValor(valor: String) : void: Permite actualizar el valor del atributo.

**5. Clasificacion**

Responsabilidad: Esta clase se encarga de la clasificación de los activos de datos, indicando el nivel de confidencialidad o tipo de clasificación.

Atributos:

- nivel: String: Nivel de clasificación (por ejemplo, "Confidencial" o "No confidencial").

Métodos:

- actualizarNivel(nivel: String) : void: Permite actualizar el nivel de clasificación de un activo.

Nota: También se incluye una indicación de los niveles de clasificación posibles, como "Confidencial" o "No confidencial".

## Persistencia

**6. RepositorioActivoDeDatos**

Responsabilidad: Actúa como repositorio de almacenamiento para los activos de datos, permitiendo guardarlos, buscarlos y recuperarlos.

Métodos:
- guardar(activo: ActivoDeDatos) : void: Guarda un activo de datos en el repositorio.
- buscar(id: String) : ActivoDeDatos: Busca un activo de datos específico por su ID.
- obtenerTodos() : List<ActivoDeDatos>: Recupera todos los activos de datos almacenados en el repositorio.

**7. ConexionBaseDeDatos**

Responsabilidad: Se encarga de gestionar la conexión a la base de datos para permitir la persistencia de datos.

Métodos:
- conectar() : void: Inicia o gestiona la conexión a la base de datos para que el repositorio pueda interactuar con los datos almacenados.

## Diagrama 

![Imagen de WhatsApp 2024-11-15 a las 20 58 24_4ff0a747](https://github.com/user-attachments/assets/1d05e7f3-e230-4da2-a085-9b7d6ed97774)


# Implementación
A partir de los diagramas realizados en la iteración anterior mediante la herramienta VisualParadigm se generarán las clases automaticamente con una estructura de codigo. 

Nuestro código esta disponible en:
- [main_servidor/mapear_informacion](https://github.com/srodriguez1301/2024-ISO2-C02/tree/main_servidor/mapear_informacion)

*código aún por hacer*
