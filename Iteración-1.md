
![image](https://github.com/user-attachments/assets/97f8bd61-5117-408e-b767-dbb04fc52a3f)

En esta iteración debemos de elaborar el **mapa de activos de datos**.


# Requisitos

# Análisis
Se han elaborado los Diagramas de Clases de Análisis, los cuales incluyen las siguientes clases:



# Diseño
Este diseño fue realizado el 3 de Noviembre.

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

# Pruebas