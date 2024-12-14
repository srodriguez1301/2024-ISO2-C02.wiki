
## 📋 Índice de Actas

<div align="center">

| Nº Acta       | 📌 **Título**                                      | 📅 **Fecha**    |
|:-------------:|:--------------------------------------------------:|:--------------:|
| [1º](#-1º-acta) | **Primera Reunión y Organización**       | 🗓️ 10/10/2024  |
| [2º](#-2º-acta) | **Preparar el entorno git**                      | 🗓️ 20/10/2024  |
| [3º](#-3º-acta) | **Reunir Requisitos y Avanzar Trabajo Teórico**  | 🗓️ 31/10/2024  |
| [4º](#-4º-acta) | **Terminar CdU y Diagrama de Clases**            | 🗓️ 03/11/2024  |
| [5º](#-5º-acta) | **Crear Proyecto Maven y Trabajo Teórico 1**     | 🗓️ 10/11/2024  |
| [6º](#-6º-acta) | **Acabar Iteración 0 y Seguir con Iteración 1**  | 🗓️ 17/11/2024  |
| [7º](#-7º-acta) | **Preparar Implementación Maven y Trabajo Teórico** | 🗓️ 23/11/2024  |
| [8º](#-8º-acta) | **Empezar la Iteración 3**                       | 🗓️ 28/11/2024  |
| [9º](#-9º-acta) | **Empezar la Iteración 4**                       | 🗓️ 06/12/2024  |
| [10º](#-10º-acta) | **Empezar la Iteración 5**                       | 🗓️ 11/12/2024  |
| [11º](#-11º-acta) | **Empezar la Iteración 5y y terminar el TT2**                       | 🗓️ 11/12/2024  |

</div>



---


# 📑 1º Acta
### **📌 Título:** Primera Reunión y Organización


## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
| **Rol**                | **Integrantes**     |
|------------------------|---------------------|
| **Expertos en GitHub**  | Raúl y Álvaro       |
| **Secretario**          | Manuel             |
| **Expertos en Maven**   | Alonso y Steven    |
| **Coordinadora**        | Sandra             |

---

### **📝 Puntos clave de la reunión:**
1. Añadir issues.
2. Crear el Excel de las horas imputadas.
3. Revisión de dudas y acuerdos tomados.

---

### **🔍 Próximos pasos:**
- Reunir requisitos y organizarlos.
- Preparar la reunión para la semana siguiente.

---

# 📑 2º Acta
### **📌 Título:** Preparar el entorno git
 
**Fecha:** 🗓️ 20/10/2024  

## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
- **⏳ Duración:** 2 Horas (de 11:00 a 13:00)  
- **💻 Plataforma:** Teams  

Hemos estado clonando el repositorio en local en el entorno de eclipse.  
Explicado por los expertos en Github Raúl y Álvaro.  

---

### Preparar el repositorio  
Hemos clonado todos el repositorio en eclipse y hemos probado la conexión.  
A través de la extensión terminalTM y instalando git en nuestros ordenadores.  
Hemos comprobado la instalación con `git --version` y luego, dentro de la ruta, probamos `git branch` y nos salió a todos la rama en la que estábamos.  

---

### Prueba de funcionamiento  
Para una pequeña prueba de funcionamiento hemos hecho todos un push a la rama principal.  
Creando un directorio llamado `doc` y un archivo `prueba.md` donde hemos añadido todos nuestros nombres.  
Realizando esto todos usamos los comandos `git add`, `git commit -m` y, por último, el `git push origin main` que añade el contenido a nuestro repositorio remoto.  

Los integrantes Álvaro y Raúl han sido los que han ayudado en esta prueba.  
Por último, hemos tenido un problema al hacer push, pero se ha resuelto haciendo `git pull`, que sirve para actualizar los cambios realizados en el repositorio remoto.  

---

### Revisión de acuerdos tomados  
La semana pasada nos dimos cuenta de las tareas que nos faltaban como la hoja de excel, que la ha realizado Raúl incluyendo esta reunión que ha durado 2 horas.  
Actualmente ya no nos encontramos en sobrecoste debido a que cada miembro ha aportado en esta reunión. Hemos añadido issues como el de que debemos crear el excel que ya ha sido creado.  

---

### Dudas  
Nos ha surgido la duda de si es obligatorio controlar los repositorios locales en Eclipse, ya que en otras asignaturas hemos clonado repositorios en local y los hemos visualizado y gestionado desde Visual.  
Debido a esto tenemos más manejo en el entorno de Visual y tendríamos preferencia a realizar el repositorio ahí.  

---

### Puntos por hacer  
En la próxima reunión hemos acordado aprender a crear ramas y gestionarlas en nuestros repositorios locales y remotos, así como hacer fetch para conectarlos.  
También debemos reunir los requisitos y ordenarlos por orden de preferencia respecto al proyecto.  
Por último, nuestros expertos en Maven deberán prepararse para explicarnos cómo se usa y cómo adaptarlo a nuestro proyecto, para próximas reuniones.  

# 📑 3º Acta
### **📌 Título:** Reunir Requisitos y Avanzar Trabajo Teórico

**Fecha:** 🗓️ 31/10/2024  

## **👥 Asistencia:**  
✔️ Todos (algunos presencialmente).  

## **📋 Detalles:**  
- **⏳ Duración:** 2 Horas (de 10:00 a 12:00).  
- **💻 Plataforma:** Teams

En esta reunión nos hemos centrado en reunir requisitos y avanzar en el primer trabajo teórico.  

---

### Reunir Requisitos  
Primero hemos identificado los requisitos en el enunciado del proyecto y empezado un pequeño análisis.  
Hemos incluido este análisis inicial en la carpeta `doc` para poder consultarlo en reuniones posteriores.  

En este análisis hemos incluido:  
- Requisito: Un título  
- Descripción: Una breve descripción de la funcionalidad del requisito  
- Actores: Los actores involucrados en ese requisito  
- Flujo: Acciones que debería realizar para cubrir ese requisito  

---

### Ramas  
Hemos creado una rama únicamente para el trabajo teórico donde realizaremos cambios y commits relacionados con el trabajo teórico.  

---

### Organizar repositorio  
Para seguir de manera correcta hemos organizado nuestro repositorio en pocos directorios para simplificar.  
Antes de esto, hemos borrado las pruebas realizadas en la primera reunión al aprender a utilizar commits, pero ya hemos eliminado todas las pruebas subidas.  

Esta es la estructura que hemos acordado para el git:  
- `Doc`: Aquí tenemos documentos como Word, PDF o Excel, como el creado para las horas.  
- `Diagramas`: Contiene diagramas creados en Visual Paradigm.  
- `Trabajo teórico`: Donde incluiremos documentos y diagramas relacionados con el teórico, debido a que no es el mismo enunciado.  

Además, se explicó la estructura a todos los integrantes por los expertos en git para que no haya confusiones en la ubicación de cada archivo.  

---

### Trabajo teórico  
Hemos avanzado creando una tabla de casos de uso a partir de los requisitos, nos hemos ayudado del documento donde hemos reunido requisitos, y de ahí hemos creado una tabla numerando los casos de uso, la función principal y la prioridad que hemos acordado que debería tener.  
También explicamos cada una de las prioridades, para saber la importancia de cada caso de uso.  

---

### Puntos por hacer  
Para las siguientes reuniones deberíamos continuar con el trabajo teórico, creando el excel de fases de desarrollo, así como la planificación en horas de cada integrante para luego estimar horas y costes totales o por fases.  
Tenemos que continuar por Diseño para terminar esta primera iteración.  

---

### Dudas resueltas  
Hemos decidido controlar todo el git con Eclipse ya que nos funciona a todos.  
El issue de crear el Excel con las horas trabajadas ya está subido; al acabar esta reunión lo hemos actualizado con las horas computadas actuales.  
Ya no nos encontramos en sobrecoste.  

---

# 📑 4º Acta
### **📌 Título:** Terminar CdU y Diagrama de Clases
 
**Fecha:** 🗓️ 03/11/2024  

## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
- **⏳ Duración:** 2 Horas (de 10:30 a 12:00).  
- **💻 Plataforma:** Teams  

---

En esta reunión hemos modificado los CdU, hemos añadido el CdU "Realizar evaluaciones de calidad de datos".  
Además, hemos decidido empezar el diagrama de clases de diseño del primer CdU.  

---

### Terminar casos de uso  
Hemos añadido un último caso de uso que nos faltaba para evaluar la calidad de los datos.  
Tras esto, tenemos 16 casos de uso y no se plantea añadir más.  

---

### Empezar diagrama de clases de diseño del CdU1  
Hemos empezado el diagrama de clases de diseño añadiendo las capas de presentación, dominio y persistencia.  
Hemos identificado sus posibles clases y relacionado entre sí cada una de ellas.  
Más adelante se irán añadiendo a estas clases sus atributos y métodos.  

---

### Excel  
Hemos planificado las iteraciones y realizaremos la suma de las horas y de los costes.  

---

### Trabajo teórico  
Tenemos empezado el Excel del trabajo teórico. Su elaboración está en curso.  

---

### Puntos por hacer  
Para la siguiente reunión continuaremos con la iteración 1.  
- Tenemos que terminar el Excel de horas computadas.  
- Tenemos que terminar el diagrama de clases de diseño del CdU1.  
- Tenemos que terminar el Excel del trabajo teórico.  

---

### Dudas  
Investigar si se debería crear diferentes ramas en el git y acceder al Word mediante enlaces en vez de subir el propio fichero.  

---

# 📑 5º Acta
### **📌 Título:** Crear Proyecto Maven y Trabajo Teórico 1

**Fecha:** 🗓️ 10/11/2024  

## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
- **⏳ Duración:** 1.5 Horas (de 11:00 a 12:30).  
- **💻 Plataforma:** Teams  

Hemos configurado el repositorio como proyecto Maven y además hemos revisado finalmente el trabajo teórico.  

---

### Configuración de proyecto Maven  
En nuestro proyecto local hemos configurado Maven, lo cual nos ha añadido un archivo `pom.xml` donde hemos incluido los submódulos que vamos a crear.  
Esto nos servirá para tener las bibliotecas locales para todos nuestros módulos.  

---

### Trabajo teórico  
- Hemos terminado de desarrollar nuestras características de calidad, con un informe de calidad final con los requisitos no funcionales que añadiríamos al desarrollo.  
- La gestión de configuración también la hemos revisado y la hemos puesto en común.  
- La planificación ya ha sido revisada; hemos sumado las horas y costes de cada iteración por cada miembro, resultando todo en la organización en fases de cada iteración con costes y horas.  
- Por último, un calendario de la organización del proyecto.  

---

### Puntos por hacer  
- Crear clases de la iteración 1 correspondientes al diagrama de clases.  
- Crear los submódulos para cada caso de uso en Maven y crear dependencias entre ellos también.  
- Añadir un control de versiones en la Wiki en nuestro Excel de planificación.  

---

### Dudas  
No hemos aclarado la utilización de Maven en nuestro proyecto del repositorio.  

---

# 📑 6º Acta
### **📌 Título:** Acabar Iteración 0 y Seguir con Iteración 1

**Fecha:** 🗓️ 17/11/2024  

## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
- **⏳ Duración:** 1:30 Horas (de 11:00 a 12:30).  
- **💻 Plataforma:** Teams   

Hemos terminado la documentación de la Iteración 0 en la Wiki y comenzado con la Iteración 1.  

---

### Terminar Iteración 0  

- Hemos creado un apartado en la Wiki para documentar la Iteración 0 y seguido el proceso unificado de desarrollo (PUD) para organizar los requisitos en casos de uso y dar prioridad.  
- Hemos asignado un requisito funcional a cada caso de uso.  
- Para la planificación, hemos asignado un caso de uso a cada iteración.  
- Por último, hemos estimado el esfuerzo, duración y coste del proyecto.  

**Nota:** Faltan los diagramas de casos de uso de esta iteración.  

---

### Iteración 1 (a hacer)  

- Hemos seleccionado el caso de uso a desarrollar y seguiremos las fases RADIT, documentándolas en la Wiki.  
- Tenemos que identificar los requisitos principales y secundarios tanto del servidor como del cliente.  
- **Análisis:** Necesitamos incluir los diagramas de clases de análisis.  
- **Diseño:** Hay un diagrama, pero está mal, ya que no diferencia entre servidor y cliente.  
- **Implementación y Testing:** Aún no se han planteado.  

---
### Asignación Iteración 1  

| **Tarea**              | **Responsables**      |
|------------------------|-----------------------|
| **Requisitos y análisis** | Alonso y Sandra       |
| **Diseño**               | Raúl y Steven         |
| **Implementación**       | Raúl y Steven         |
| **Testing**              | Álvaro y Manuel       |


---

### Puntos por hacer  

- Terminar la Iteración 1.  
- A partir de los diagramas generados en Visual Paradigm, generar código de implementación.  
- Asegurar que Maven funciona correctamente e implementar Testing con JUnit.  

---

### Dudas  

- No sabemos si los roles asignados en el trabajo teórico deben usarse en cada iteración.  
- No está claro qué hacer con los roles iniciales, como expertos en git o maven.  

---

# 📑 7º Acta
### **📌 Título:** Preparar Implementación Maven y Trabajo Teórico

**Fecha:** 🗓️ 23/11/2024  

## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
- **⏳ Duración:** 2 Horas (de 12:00 a 14:00).  
- **💻 Plataforma:** Teams  

---

### Implementación Maven  

Hemos creado una carpeta llamada `src` donde hemos configurado dos proyectos: servidor y cliente. En cada uno de los proyectos se han creado sus respectivos submódulos.  

---

### Implementación de ramas  

Hemos añadido los proyectos correspondientes a las ramas de Maven. En la rama `main-servidor`, añadimos el proyecto Maven del servidor para mantener la modularidad del proyecto.  

---

### Trabajo teórico  

Hemos realizado las asignaciones de cada punto de los problemas a las 3 parejas del proyecto:  

### Asignación por Problemas

| **Problema** | **P1, P2, P3**        | **P4, P5, P6**        | **P7, P8, P9**        |
|--------------|-----------------------|-----------------------|-----------------------|
| **Problema 1** | Sandra y Steven       | Raúl y Álvaro         | Alonso y Manuel       |
| **Problema 2** | Raúl y Álvaro         | Alonso y Manuel       | Sandra y Steven       |
| **Problema 3** | Alonso y Manuel       | Sandra y Steven       | Raúl y Álvaro         |
  

---

Hemos creado los repositorios y, en las próximas horas, realizaremos un push para subirlos a GitHub.  

---

### Iteración 1  

Aún nos queda por hacer la implementación y el testing. Vamos con retraso respecto a la siguiente iteración.  
Ya tenemos los archivos creados, por lo que solo queda subirlos a GitHub y hacer las pruebas.  

---

### Iteración 2  

Al terminar la Iteración 1, comenzaremos la Iteración 2.  

---

# 📑 8º Acta
### **📌 Título:** Empezar la Iteración 3
  
**Fecha:** 🗓️ 28/11/2024  

## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
- **⏳ Duración:** 2 Horas (de 16:30 a 17:30).  
- **💻 Plataforma:** Teams 

---

### Subir control de versiones Iteración 2  

Una vez finalizada la Iteración 2, falta añadir el versionado de nuestro proyecto en el apartado de trazabilidad. Se subirá esta misma tarde.  

---

### Empezar Iteración 3  

Ya que hemos terminado la Iteración 2, daremos comienzo a la tercera iteración lo más pronto posible.  
Hemos tenido un sobrecoste de 2 días en la iteración anterior.  

---

### Puntos por hacer  

- Para la siguiente reunión, terminaremos la Iteración 3.  
- Progresaremos con los repositorios del trabajo teórico.  

---

# 📑 9º Acta
### **📌 Título:** Realizar la Iteración 4

**Fecha:** 🗓️ 06/12/2024  

## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
- **⏳ Duración:** 1 Hora (de 10:00 a 11:00).  
- **💻 Plataforma:** Teams  

---

## Terminar la Iteración 4

Ya hemos completado las fases de requisitos y análisis. Aún queda por finalizar el resto de las fases.

---

## Continuar Trabajo Teórico 2

Hemos avanzado considerablemente en el trabajo teórico. Se han creado repositorios individuales para cada problema, y su desarrollo está en marcha, con algunos de ellos prácticamente finalizados. 

Vamos muy bien con los tiempos y seguiremos así.

---

# 📑 10º Acta
### **📌 Título:** Realizar la Iteración 5

**Fecha:** 🗓️ 11/12/2024  

## **👥 Asistencia:**  
✔️ Todos  

## **📋 Detalles:**  
- **⏳ Duración:** 1 Hora (de 09:00 a 10:00).  
- **💻 Plataforma:** Teams  

---

## Terminar la Iteración 5

Hoy tenemos que empezar la quinta iteración. La elaboracion se ira realizando conforme a la planificación.

# 📑 11º Acta.
### **📌 Título:** Realizar la Iteración 6 y el testing del 2º Trabajo Teórico

**Fecha:** 🗓️ 14/12/2024  

## **👥 Asistencia:**  
✔️ Todos.  

## **📋 Detalles:**  
- **⏳ Duración:** 2 Horas (de 13:00 a 15:00).  
- **💻 Plataforma:** Teams

En esta reunión nos hemos centrado en reunir requisitos y avanzar en el primer trabajo teórico. 

---

## Empezar la Iteración 6.

Hoy empezaremos la iteración nº6, esta es la última iteración que tenemos planificado realizar en este proyecto.

---

## Realizar Test del Segundo Trabajo Teórico.

Tenemos que realizar los test del código implementado en el trabajo teórico en cada uno de nuestros repositorios.

## Realizar Autoevaluación.

Cuando terminemos la iteración nº6 haremos nuestra autoevaluación de la asignatura.

---
