Este documento describe las estrategias de diseño, implementación y validación de pruebas utilizadas para abordar tres problemas específicos en el desarrollo y validación de software. A continuación, se detalla el análisis realizado para cada problema.

---
# Problema 1: Validación de una Clase Persona

## Enunciado
Se requiere implementar y probar una clase `Persona` que inicialice objetos con atributos válidos y permita realizar validaciones según las siguientes características:  
- Determinar si la persona es mayor de edad.  
- Verificar si la persona tiene nacionalidad europea.  
- Comprobar si cumple los requisitos para matricularse en un doctorado, considerando una titulación de nivel máster o superior.  

El programa debe incluir una interfaz de línea de comandos para interactuar con la clase y gestionar excepciones adecuadamente. Además, se debe evitar el acoplamiento entre la lógica de dominio y la interfaz de usuario.  

---

## 1. Pseudocódigo del Método Principal.
El pseudocódigo incluye la implementación de los métodos clave para validar los estados de una persona:  

```python
class Persona:
    def __init__(self, nombre, apellidos, edad, nacionalidad, titulacion, certificado_ingles):
        # Inicializar atributos
        self.nombre = nombre
        self.apellidos = apellidos
        self.edad = edad
        self.nacionalidad = nacionalidad
        self.titulacion = titulacion
        self.certificado_ingles = certificado_ingles

    def es_mayor_de_edad(self):
        return self.edad >= 18

    def es_europeo(self):
        paises_europa = ["España", "Francia", "Italia"]
        return self.nacionalidad in paises_europa

    def puede_matricularse_doctorado(self):
        return self.titulacion.get("Master", False) or self.titulacion.get("Superior_Master", False)
```

## 2. Variables Identificadas.
Se identificaron las siguientes variables relevantes para las pruebas:

- Edad (int): Rango relevante para verificar la mayoría de edad.
- Nacionalidad (String): Determina si pertenece a un país europeo.
- Titulación (Boolean): Máster: True/False. Superior a máster: True/False.
- Certificado de inglés (Boolean).
- Nombre y apellidos (String).
- Correo electrónico (String).
- Teléfono (String).

## 3. Valores de Pruebas Identificados.

![Captura](https://github.com/user-attachments/assets/a4185fc6-4fa3-45be-a774-48c6c25c0d6c)

## 4. Cálculo del Número Máximo de Casos de Prueba
Se calcularon las combinaciones posibles usando diferentes estrategias:

- **Each-use:**

Se garantiza que cada valor sea probado al menos una vez.
Fórmula: Número máximo de valores de una variable.
Resultado: **9 casos** (variable con más valores: Edad).

- **Pairwise:**

Se generan combinaciones entre pares de variables.
Fórmula: Producto de las dos variables con más valores.
Resultado: 9 * 7 = **63 casos.**

- **N-wise:**

Se generan todas las combinaciones posibles de valores.
Fórmula: Producto de los valores de todas las variables.
Resultado: 3 * 3 * 3 * 3 * 9 * 7 * 3 * 3 * 4 = **183,707 casos.**

## 5. Conjunto de Casos de Prueba para Each-Use.

![Captura](https://github.com/user-attachments/assets/676c2867-fe58-4584-b922-48ba061f595c)

## 6. Conjunto de Casos de Prueba para Pairwise.

![Captura](https://github.com/user-attachments/assets/a7a796d8-f48c-4962-91e2-4e286e56996f)

## 7. Conjunto de Casos de Prueba para Cobertura de Decisiones

- **Primera Decisión:** Validar mayoría de edad

if edad >= 18:
    return "Mayor de edad"

Casos:

edad = 17 → False.
edad = 18 → True.

- **Segunda Decisión:** Validar nacionalidad europea

if nacionalidad in ["España", "Francia", "Italia"]:
    return "Europeo"

Casos:

nacionalidad = "España" → True.
nacionalidad = "Japón" → False.

- **Tercera Decisión:** Validar elegibilidad para doctorado

if titulacion["Master"] or titulacion["Superior_Master"]:
    return "Apto para doctorado"
else:
    return "No apto para doctorado"

Casos: 

{Master: True, Superior: False}: Apto para doctorado
{Master: False, Superior: True}: Apto para doctorado
{Master: False, Superior: False}: No apto para doctorado


## 8. Conjunto de Casos de Prueba para Cobertura MC/DC

La cobertura MC/DC (Modified Condition/Decision Coverage) asegura que cada condición individual en una decisión afecte el resultado de la misma, considerando una combinación mínima de casos. A continuación, se detallan los casos necesarios para cumplir con MC/DC.

---

![Captura](https://github.com/user-attachments/assets/c6e5d4cf-4495-42ba-b3c5-f45201fd047e)
![Captura](https://github.com/user-attachments/assets/352a8bb3-f7fa-470d-8c56-1d7017e939ad)


## 9. Análisis de Cobertura Alcanzada.

- Combinatoria total **(N-wise)**:

Cobertura completa que prueba todas las combinaciones posibles (183,707 casos).
Ventaja: Detecta cualquier defecto relacionado con múltiples interacciones.
Desventaja: Coste y tiempo de ejecución elevado.

- **Each-use:**

Cobertura básica que asegura que cada valor sea probado al menos una vez (9 casos).
Ventaja: Bajo coste y ejecución rápida.
Desventaja: No cubre interacciones entre variables.

-**Pairwise:**

Cobertura moderada que asegura la prueba de combinaciones entre pares de variables (63 casos).
Ventaja: Buen equilibrio entre coste y detección de errores.
Desventaja: No detecta errores complejos con más de dos variables involucradas.
